# Frigate down in Gatus: one timed-out OIDC discovery fetch left its SecurityPolicy invalid

| | |
|---|---|
| Date | 2026-12-08 |
| Alert | None. Gatus showed Frigate down. |
| Impact | Frigate's web UI returned 500 to every request for about 27 minutes. Recording and detection kept running; only the route was down. |
| Status | Resolved (controller restarted; static endpoints in [#138](https://github.com/heathbar2151/utopia-planitia/pull/138)) |

## What happened

- 20:41 Envoy Gateway rebuilt Frigate's config after its Service and EndpointSlice were re-added to its resource tree. To build the OIDC filter, it fetched `https://${SECRET_HOST_AUTHENTIK}.${SECRET_DOMAIN}/application/o/frigate/.well-known/openid-configuration`. The fetch timed out.
- The SecurityPolicy `frigate-oidc` went `Accepted=False` with reason `Invalid` (`Invalid OIDC: ... context deadline exceeded`). Envoy Gateway logged `setting 500 direct response in routes due to errors in SecurityPolicy` and Frigate's route started returning 500.
- Gatus expects a 302 redirect to Authentik from this route, so it showed Frigate down. The Frigate pod, Authentik and the other nine OIDC policies stayed healthy.
- About 21:05 the discovery URL answered in under 0.1 seconds from the `network` namespace. The policy was still invalid: Envoy Gateway does not retry a failed discovery fetch.
- 21:08 `envoy-gateway` restarted. All ten policies came back `Accepted`, and Frigate returned 302 again.

## Root cause

- **Trigger:** one discovery fetch to Authentik timed out while Envoy Gateway rebuilt Frigate's config.
- **Underlying condition:** a SecurityPolicy that sets only `issuer` makes Envoy Gateway fetch the discovery document every time it builds the config. One failed fetch marks the policy invalid and puts a 500 on the route. Envoy Gateway has no retry setting for that fetch and doesn't retry by itself. Any of the ten OIDC policies could fail this way.

Changing an annotation on the policy doesn't help. Envoy Gateway only rebuilds a policy when its `metadata.generation` changes.

## Fix

Restart the Envoy Gateway controller. The Envoy proxy pods keep serving their current config while it restarts. See the [runbook](../runbooks/envoy-gateway-securitypolicy-invalid.md) for the checks before and after.

```sh
# Run from the repo root
mise exec -- kubectl rollout restart deploy/envoy-gateway -n network
```

## Prevention

- [x] Every OIDC SecurityPolicy now sets `authorizationEndpoint`, `tokenEndpoint` and `endSessionEndpoint` ([#138](https://github.com/heathbar2151/utopia-planitia/pull/138)), so Envoy Gateway has nothing to fetch when it builds them. Authentik's authorize and token paths are the same for every application; only the end-session path names the application. New OIDC policies should set all three.
- [ ] Alert on any SecurityPolicy with `Accepted=False`. Gatus caught this one only because Frigate has a check; a policy on a route without a check would fail silently.

## How to check

```sh
# Run from the repo root

# Every policy Accepted=True
mise exec -- kubectl get securitypolicy -A -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{": "}{range .status.ancestors[*]}{range .conditions[*]}{.type}={.status} {.reason}{" "}{end}{end}{"\n"}{end}'

# No 500 direct responses set by a policy, expect nothing
mise exec -- kubectl logs -n network deploy/envoy-gateway --since=1h | grep 'direct response'
```

In Gatus, Frigate is green (302 to Authentik).
