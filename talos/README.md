# Talos

Declarative [Talos Linux](https://www.talos.dev) machine configuration for the cluster, built from
composable multi-document patches. Nothing in this directory is applied automatically; configs are
rendered on demand and pushed to nodes with `talosctl`.

## Layout

| Path                          | Purpose                                                     |
| ----------------------------- | ----------------------------------------------------------- |
| `cluster.yaml.j2`             | Documents applied to every node                             |
| `controlplane.yaml.j2`        | Control-plane-only documents, including `machine.type`      |
| `workers.yaml.j2`             | Worker-only documents, including `machine.type`             |
| `nodes/<role>/<node>.yaml.j2` | Per-node documents (zone)                                   |
| `schematic.yaml.j2`           | Shared [Image Factory](https://factory.talos.dev) schematic |
| `schematics/<node>.yaml.j2`   | Optional per-node schematic override                        |
| `mise.toml`                   | Tasks (`mise run //talos:...`)                              |

## Rendering

`mise run //talos:render-config <node>` builds the final machine config in three layers:

```
talosctl machineconfig patch <(cluster.yaml.j2) \
    -p @<(controlplane.yaml.j2 | workers.yaml.j2) \
    -p @<(nodes/<role>/<node>.yaml.j2)
```

Each layer passes through `minijinja-cli` (strict Jinja templating) before `talosctl` merges them.
The schematic ID and the node name arrive as `-D` defines. Later patches strategically merge into earlier ones:
documents with the same kind/name are deep-merged, new documents are appended.

Two conventions keep the layers honest:

- **Directory placement is the single source of truth for a node's role.** The role patch is chosen
  by which `nodes/<role>/` directory contains the node file, and `machine.type` is set by the role
  patch, not the node file. A node cannot claim one role by filename and another by content.
- **Secrets never live in this repo.** The 1Password document `talos` in the `kubernetes` vault
  holds the secrets bundle that `talosctl gen secrets` writes. The templates read its values by
  key path, for example `{{ certs.os.crt }}`.

## Schematics

The schematic defines the Image Factory build (system extensions, kernel args). The hidden
`//talos:schematic-id` task POSTs it to the factory and gets back a content-addressed ID, which is templated into
the `UnattendedInstallConfig` installer image and used by `download-image` and `upgrade-node`.

Resolution is per node: `schematics/<node>.yaml.j2` wins when present, otherwise the shared
`schematic.yaml.j2` applies. Overrides are complete files, not deltas, so a change to the shared
schematic has to be repeated in them. Only `gamma` has one, which adds `libvirtd`.

## Virtual machines

`gamma` runs virtual machines with [Talos Hypervisor](https://docs.siderolabs.com/hypervisor/overview/what-is-talos-hypervisor).
Kubernetes doesn't see them, so `WorkloadResourceConfig` in its node file splits the memory between
pods and virtual machines. Their disks live on the USB SSD, which `reset-node` leaves alone. The image
library is a directory on `EPHEMERAL`, which it wipes. Neither has replicas.

Virtual machines attach to `bond0.10`, the `agents` VLAN. Cilium drops tagged frames on `bond0` unless
the VLAN is in its `bpf.vlanBypass`.

The extension comes with the installer image, so upgrade the node before you apply its config. The
first upgrade doesn't finish by itself: libvirt waits for the `passwd` and `group` files in that
config, so the node stays in `booting` and cordoned. Apply the config from a second terminal once the
node is back:

```sh
mise run //talos:upgrade-node gamma
mise run //talos:apply-node gamma # in a second terminal
talosctl -n gamma get storagepoolstatuses
talosctl -n gamma get contentlibrarystatuses
```

### gammabox

`gammabox` is an always-on NixOS devbox. It waits in `pending` until the NixOS installer is in the
`images` library, so upload that once the config is applied:

```sh
curl -fLo nixos-minimal.iso https://channels.nixos.org/nixos-unstable/latest-nixos-minimal-x86_64-linux.iso
talosctl -n gamma hypervisor content-library upload images nixos-minimal.iso
talosctl -n gamma get virtualmachinestatuses
```

The installer needs a screen: `talosctl -n gamma hypervisor vnc gammabox` opens the console on a
local port for a VNC viewer. A disk can grow but never shrink.

## Gotchas

- `machine.ca` merges as a cert+key **unit**: a patch supplying only `key` blanks `crt`. This is
  why `controlplane.yaml.j2` repeats the `crt` reference alongside the key.
- The secrets bundle holds certificates and keys base64-encoded (the v1alpha1 format), but the CA
  and service account documents take PEM. When `talosctl` parses the patch, the YAML `!!binary` tag
  decodes the base64.
- If a template names a bundle key that does not exist, the `minijinja-cli` error prints the first
  100 characters of the secret values near that line.
- Workers don't hold the cluster CA key. `workers.yaml.j2` trusts the CA certificate through
  `acceptedCAs` in `KubeAPIServerCAConfig` instead.
- Talos deletes every directory in `/etc/cri/conf.d/hosts` that it did not create. The registry mirror
  for spegel is therefore a `RegistryMirrorConfig` document in `cluster.yaml.j2`, and spegel does not
  write its own.

## Common tasks

```sh
mise run //talos:render-config <node>        # render a node's full machine config to stdout
mise run //talos:apply-node <node>           # render and apply (talosctl apply-config)
mise run //talos:upgrade-node <node>         # upgrade Talos using the node's schematic image
mise run //talos:upgrade-k8s <version>       # upgrade Kubernetes across the cluster
mise run //talos:validate                    # validate every node's config with a generated secrets bundle
mise run //talos:download-image <version>    # fetch a metal ISO from the Image Factory
mise run //talos:gen-talosconfig             # write a talosconfig from the secrets bundle and save it to 1Password
```

A control plane node that still runs the old configuration can rebuild the bundle that
`mise run //bootstrap:gen-secrets` replaced:

```sh
talosctl -n <node> get machineconfig v1alpha1 -o jsonpath='{.spec}' |
    talosctl gen secrets --from-controlplane-config /dev/stdin -o -
```

Verify a refactor of these templates by diffing rendered output before and after, then confirming
`render-config <node> | talosctl -n <node> apply-config -f /dev/stdin --dry-run` reports
"No changes." on every node.
