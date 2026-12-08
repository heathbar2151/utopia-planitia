# Envoy Gateway SecurityPolicy Invalid Runbook

Use this when an app behind an Envoy Gateway SecurityPolicy (Authentik login) returns 500 for every request, or Gatus shows it down, while its pod is healthy. An invalid SecurityPolicy makes Envoy Gateway put a 500 direct response on every route it targets.

Replace `<namespace>` and `<policy>` everywhere. Example incident: [Frigate, 2026-12-08](../incidents/2026-12-08-frigate-oidc-discovery-timeout.md).

## Step 1: Find the invalid policy

```sh
# Run from the repo root
mise exec -- kubectl get securitypolicy -A -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{": "}{range .status.ancestors[*]}{range .conditions[*]}{.type}={.status} {.reason}{" "}{end}{end}{"\n"}{end}'
```

Look for `Accepted=False`. Read its message:

```sh
mise exec -- kubectl get securitypolicy <policy> -n <namespace> -o jsonpath='{range .status.ancestors[*]}{range .conditions[*]}{.message}{"\n"}{end}{end}'
```

Envoy Gateway also logs it:

```sh
mise exec -- kubectl logs -n network deploy/envoy-gateway --since=6h | grep -E 'direct response|<policy>'
```

## Step 2: Decide what kind of error it is

| Message | Meaning | Go to |
|---|---|---|
| `Invalid OIDC: Get ".../.well-known/openid-configuration": context deadline exceeded` or another fetch error | Envoy Gateway couldn't fetch the discovery document once. It doesn't retry. | Step 3 |
| A missing Secret (`clientSecret`, `clientIDRef`) | The ExternalSecret hasn't synced | Check `kubectl get externalsecret -n <namespace>`; fix the sync, then Step 4 |
| A schema or field error | The manifest is wrong | Fix it in git; Flux applies it and Envoy Gateway rebuilds the policy |

All OIDC policies set `authorizationEndpoint`, `tokenEndpoint` and `endSessionEndpoint`, so a discovery fetch error means a policy is missing them. Add them (see any other `securitypolicy.yaml`) as well as restarting.

## Step 3: Check that Authentik answers now

Run a throwaway curl pod in the `network` namespace, where Envoy Gateway runs. Kyverno requires the resources and security settings.

```sh
ISSUER=$(mise exec -- kubectl get securitypolicy <policy> -n <namespace> -o jsonpath='{.spec.oidc.provider.issuer}')
mise exec -- kubectl run oidc-probe -n network --restart=Never --image=curlimages/curl:8.11.1 --overrides='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":65534,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"c","image":"curlimages/curl:8.11.1","args":["-s","-o","/dev/null","-w","%{http_code} %{time_total}s\\n","--max-time","15","'"$ISSUER"'.well-known/openid-configuration"],"resources":{"requests":{"memory":"16Mi","cpu":"10m"},"limits":{"memory":"32Mi"}},"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true}}]}}'
mise exec -- kubectl wait pod/oidc-probe -n network --for=jsonpath='{.status.phase}'=Succeeded --timeout=60s
mise exec -- kubectl logs -n network oidc-probe
mise exec -- kubectl delete pod -n network oidc-probe
```

Expect `200` in well under a second. If it still fails, fix Authentik first (`kubectl get pods -n security`). Restarting Envoy Gateway while Authentik is down makes every policy that still fetches discovery invalid.

## Step 4: Make Envoy Gateway rebuild the policy

Adding or changing an annotation doesn't work: Envoy Gateway only rebuilds a policy when its `metadata.generation` changes. Restart the controller:

```sh
mise exec -- kubectl rollout restart deploy/envoy-gateway -n network
mise exec -- kubectl rollout status deploy/envoy-gateway -n network
```

The Envoy proxy pods (`envoy-internal`, `envoy-external`) keep serving their current config during the restart. Only the controller restarts.

## Step 5: Check

Run Step 1 again: every policy shows `Accepted=True`. Then check the app's route returns a 302 to Authentik, not 500. Gatus shows it green on its next check.
