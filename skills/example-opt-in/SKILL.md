---
name: example-opt-in
description: Opt a Deployment in to deckwatch's example plugin, which injects EXAMPLE_GREETING and EXAMPLE_MOTD, an agent sidecar and a ConfigMap, and check that it worked. Use when someone wants the example plugin on a Deployment, or asks why a Deployment has no EXAMPLE_GREETING.
---

# Opt a Deployment in to the example plugin

The example plugin changes only Deployments whose `metadata.annotations` has
`example.deckwatch.io/enabled: "true"`. It ignores the pod template's
annotations, and every other Deployment.

## Before you start

deckwatch's `list_plugins` tool should show `example` as enabled and loaded.

## Opt in

Set `example.deckwatch.io/enabled: "true"` in the Deployment's own
`metadata.annotations` with a write that runs the plugin. The plugin then
acts in that same write.

- **A new Deployment:** the MCP tool `create_deployment`, or
  `POST /api/namespaces/<namespace>/deployments`, with the annotation in
  `annotations`.
- **An existing Deployment:** the MCP tool `update_deployment`, or
  `PUT /api/namespaces/<namespace>/deployments/<name>`, with
  `"annotations": {"example.deckwatch.io/enabled": "true"}`. It can be the
  only field, and the Deployment's other annotations are kept.

Use `annotations`, not `pod_annotations` or the MCP tool
`update_deployment_annotations`: those set the pod template's annotations,
which the plugin ignores.

An annotation added another way (deckwatch's YAML editor, kubectl,
`apply_manifest` or GitOps) doesn't run the plugin. It takes effect the next
time the Deployment is saved with `update_deployment`, in deckwatch's UI, or
through the REST API
([deckwatch#283](https://github.com/alexconrey/deckwatch/issues/283)).

## Check it worked

After that write, the Deployment's first container has:

- `EXAMPLE_GREETING`: the plugin's greeting setting, `Hello` by default;
- `EXAMPLE_MOTD`: read from the ConfigMap `<deployment>-example`.

Unless the plugin's `SIDECAR_ENABLED` setting is `false`, the pod also has an
`example-agent` sidecar and an `example-init` init container. deckwatch
creates the ServiceAccount `<deployment>-example` too, and runs the pod as it
unless the Deployment names a ServiceAccount other than `default`.

A container that already has one of these variables keeps its own value:
deckwatch doesn't overwrite it.

If something is missing, the write's response lists the plugin's events. An
`example.config_invalid` warning names the setting to fix. The settings are
described in [references/settings.md](references/settings.md).
