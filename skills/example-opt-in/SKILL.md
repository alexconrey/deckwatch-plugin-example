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

The plugin acts when deckwatch saves the whole Deployment, if the
Deployment's own `metadata.annotations` has the annotation at that moment.

**A new Deployment:** create it with the MCP tool `create_deployment`, with
`"example.deckwatch.io/enabled": "true"` in `annotations`, not
`pod_annotations`. That call runs the plugin.

**An existing Deployment:**

1. Add `example.deckwatch.io/enabled: "true"` to its `metadata.annotations`,
   in deckwatch's YAML editor or with
   `kubectl annotate deployment <name> -n <namespace> example.deckwatch.io/enabled=true`.
   Over MCP, `apply_manifest` can set it, but its description says to call
   it only when the user asks and has confirmed the manifest.

   Anything called `pod_annotations`, and the MCP tool
   `update_deployment_annotations`, set the pod template's annotations, which
   the plugin ignores.
2. Save the Deployment with the MCP tool `update_deployment`, in deckwatch's
   UI, or with its REST API
   (`PUT /api/namespaces/<namespace>/deployments/<name>`). That save runs the
   plugin. `update_deployment` needs a field to set: giving a container the
   image it already runs is enough.

Adding the annotation doesn't run the plugin, and neither do GitOps, scaling,
restarting, rolling back or the other changes to a single field
([deckwatch#283](https://github.com/alexconrey/deckwatch/issues/283)). In
deckwatch 0.7.0, `create_deployment` and `update_deployment` don't run it
either: only a save in deckwatch's UI or through its REST API does.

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
