# Per-Host Subnet

Per-Host Subnet maintains host-specific IPv4 routes and selected host-network state from a platform metadata service. The source and official artifacts support Linux and Windows builds, but privileged two-host and Windows upgrade/rollback validation is still required before production use.

PastureStack is an independent community effort to preserve, audit, and modernize the Rancher 1.6 ecosystem. It is not affiliated with or endorsed by Rancher Labs or SUSE.

**Upstream:** [`rancher/per-host-subnet`](https://github.com/rancher/per-host-subnet). This GitHub fork retains the upstream Git history, authorship, dates, and license notices unchanged. The migration baseline is consolidated immediately after the preserved upstream boundary; later maintenance remains visible as ordinary reviewable commits.

The upstream boundary is `v0.2.4`. This checkout targets `v0.2.9` on Linux
and Windows amd64. The Linux overlay consumes the raw binary. Deploy only
[official assets](https://github.com/PastureStack/per-host-subnet/releases)
with matching signatures and checksums. The Windows ZIP is for compatibility
review until native host and rollback tests pass.

## Current scope

- Reads a minimal host, network, and container model from the configured metadata URL.
- Maintains Linux routes marked with protocol `99`, priority `45160`, the main table, and the local source address.
- Maintains a dedicated Linux `ipset` named `pasturestack-no-host-nat`.
- Maintains Windows routes and host-port mappings created by the current process.
- Registers as the Windows service `pasturestack-per-host-subnet` when explicitly requested.

This repository does not configure a firewall, install network drivers, install or reconfigure Windows Routing and Remote Access, or remove an existing Docker network.

## Safety boundaries

The service refuses ambiguous or conflicting network state. Existing matching Windows routes and port mappings are validated but are not adopted as owned state. After a process restart, stale entries therefore require an operator audit instead of being deleted automatically.

The Windows setup script performs validation only unless `-Apply` is supplied. It requires an explicit adapter and refuses to replace a network or service that has conflicting settings.

## Requirements

- Go 1.27.5, as fixed by the `toolchain` directive and the SHA-256-verified official CI SDK; the Go language minimum remains 1.26.0.
- Linux: `ipset` plus permission to manage routes and the dedicated IP set.
- Windows: Docker with transparent-network support, PowerShell networking cmdlets, and a preconfigured running Routing and Remote Access service.
- A compatible metadata service. Real platform integration and privileged network-namespace tests remain pending.

## Build and test

```sh
go test ./...
go vet ./...
go build -trimpath -buildvcs=false ./
```

The repository also provides `scripts/test`, `scripts/validate`, and `scripts/build` for local validation. To build the `v0.2.9` package layout locally (not to reproduce the original CI archive timestamp):

```sh
RELEASE_VERSION=v0.2.9 SOURCE_DATE_EPOCH=0 make package
```

This creates `dist/artifacts/per-host-subnet-v0.2.9-linux-amd64` for the overlay
package consumer, the Linux archive, a Windows review ZIP, and `SHA256SUMS` for
all three product artifacts. Confirm each binary's embedded Go version with
`go version -m`, compare it byte-for-byte with the Linux archive entry, and
verify `SHA256SUMS` before use. Building the Windows review ZIP does not
approve it for deployment. CI additionally checks the Linux binary's reported
version and runs `govulncheck` on that exact packaged binary. Both Linux ELF and
Windows PE are checked for Go 1.27.5, CGO disabled, amd64/v1, and their target OS;
the Windows package must contain the exact original startup script. Each actual
binary is scanned as a positive `gobinary` rootfs target, with raw reports and
CycloneDX SBOMs retained. The existing `-buildvcs=false` contract embeds no VCS
identity; release provenance instead binds the original CI package bytes to the
exact source revision and tree. The PE is read and scanned, never executed by CI.

Consumers must use the versioned official Windows asset and verify its SHA-256
digest. Publication and static PE/package qualification do not establish
privileged Windows integration, two-host, upgrade, or rollback compatibility;
no deployment workflow is included at this stage.

The Windows ZIP retains the internal `rancher/` directory solely for the established Windows agent include/extraction contract. That directory is a compatibility boundary, not current product branding. New executable, service, environment, metadata-label, repository, and external asset names use PastureStack naming.

## Configuration

| Command-line option | Environment variable | Default | Purpose |
| --- | --- | --- | --- |
| `--debug` | `PLATFORM_DEBUG` | `false` | Enable debug-level logs. |
| `--metadata-url` | `PLATFORM_METADATA_URL` | `http://metadata/2016-07-29` | Metadata API base URL. |
| `--metadata-ca-root` | `PLATFORM_CA_ROOT` | empty | Additional PEM CA root for HTTPS metadata. |
| `--metadata-startup-timeout` | `PLATFORM_METADATA_STARTUP_TIMEOUT` | `2m` | Maximum metadata readiness wait. |
| `--watch-interval` | `PLATFORM_WATCH_INTERVAL` | `5s` | Long-poll and retry interval. |
| `--enable-route-update` | `PLATFORM_ENABLE_ROUTE_UPDATE` | `false` | Enable managed host routes. |
| `--route-update-provider` | `PLATFORM_ROUTE_UPDATE_PROVIDER` | `host-gateway` | Route implementation. |
| `--nat-interface` | `PLATFORM_NAT_INTERFACE` | empty | Required Windows interface for host-port mappings. |

Windows-only service actions are available through `--register-service` and `--unregister-service`.

The metadata contract uses these labels:

- `io.pasturestack.network.per-host-subnet.subnet`
- `io.pasturestack.network.per-host-subnet.router-ip`
- `io.pasturestack.network.per-host-subnet.override-agent-ip`

## Windows validation and setup

Run the script first without `-Apply`:

```powershell
.\startup_per-host-subnet.ps1 -AdapterName "Ethernet 2"
```

After reviewing the detected subnet, router address, existing network, executable path, and prerequisites, repeat with `-Apply`. The script creates the named transparent network only when absent, writes service-specific environment variables, registers the service, and starts it.

## Licensing and provenance

The repository remains under the existing Apache License 2.0 terms in [LICENSE](LICENSE). Preserved source history and upstream attribution are documented in [ORIGIN.md](ORIGIN.md). Direct dependency terms are recorded in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); their license texts are included under `third_party/licenses`.
