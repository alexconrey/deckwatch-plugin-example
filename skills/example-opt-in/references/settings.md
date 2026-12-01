# The example plugin's settings

The operator sets these in deckwatch's settings form for the plugin. A
setting that isn't set uses its default.

| Setting | Type | Default | Effect |
|---|---|---|---|
| `GREETING` | text | `Hello` | Injected as `EXAMPLE_GREETING` |
| `API_TOKEN` | secret | none | Sent as a Bearer token when calling `WEBHOOK_URL` |
| `SIDECAR_ENABLED` | `true` or `false` | `true` | Injects the `example-agent` sidecar and the `example-init` init container |
| `SIDECAR_SIZE` | `small`, `medium` or `large` | `small` | The agent sidecar's resource requests and limits |
| `SIDECAR_IMAGE` | text | `registry.k8s.io/pause:3.10` | The agent sidecar's image |
| `EXTRA_ENV` | key/value pairs | none | More environment variables for opted-in Deployments |
| `TOKEN_SECRET` | text | none | Name of a Secret with a `token` key, injected as `EXAMPLE_TOKEN`. The pod doesn't start if the Secret or the key is missing |
| `WEBHOOK_URL` | text | none | Called after an example cache is provisioned. Its host must be in the plugin's `allowed_hosts` |
| `EXAMPLE_ROLE_ARN` | text | none | IRSA role for the ServiceAccount. It arrives only if the operator lists `EXAMPLE_ROLE_ARN` in the plugin's `inherit_env_keys`; otherwise the plugin uses deckwatch-plugin-aws's `role_arn` output, when that plugin runs first |

If `SIDECAR_ENABLED`, `SIDECAR_SIZE` or `EXTRA_ENV` can't be used, for example
`SIDECAR_SIZE` set to `huge`, the plugin uses the default instead and reports
an `example.config_invalid` warning that names the setting.
