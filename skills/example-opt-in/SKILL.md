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

1. Add `example.deckwatch.io/enabled: "true"` to the Deployment's
   `metadata.annotations`.
2. Have the Deployment saved through deckwatch's UI or its REST API
   (`PUT /api/namespaces/<namespace>/deployments/<name>`). That save is what
   runs the plugin.

In deckwatch 0.7.0 nothing else runs it: not the MCP tools
`create_deployment`, `update_deployment` or `apply_manifest`, not the YAML
editor, and not kubectl or GitOps
([deckwatch#283](https://github.com/alexconrey/deckwatch/issues/283)). If you
can only use MCP tools, add the annotation, then ask the operator to save the
Deployment in deckwatch's UI.

## Check it worked

After the save, the Deployment's first container has:

- `EXAMPLE_GREETING`: the plugin's greeting setting, `Hello` by default;
- `EXAMPLE_MOTD`: read from the ConfigMap `<deployment>-example`.

Unless the plugin's `SIDECAR_ENABLED` setting is `false`, the pod also has an
`example-agent` sidecar and an `example-init` init container. deckwatch
creates the ServiceAccount `<deployment>-example` too, and runs the pod as it
unless the Deployment names a ServiceAccount other than `default`.

A container that already has one of these variables keeps its own value:
deckwatch doesn't overwrite it.

If something is missing, the save's response lists the plugin's events. An
`example.config_invalid` warning names the setting to fix. The settings are
described in [references/settings.md](references/settings.md).
