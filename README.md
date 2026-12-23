# octeon-flowtable

Hardware-accelerated NAT and routing on OpenWrt for the **Ubiquiti EdgeRouter Lite 3
(ERLite-3)** and the **UniFi Security Gateway USG-3P**, both built on the Cavium
**Octeon+ CN5020**.

It is a clean-room **nftables flow-offload backend** for the CN50xx packet engine:
once a connection is established, its packets are rewritten in the hardware packet
buffer (NAT, next-hop MAC, TTL/hop limit, VLAN and PPPoE headers, with incremental
checksums) and sent straight to the hardware transmit queues. No skb is built and the
Linux stack is not involved. Everything else takes the normal kernel path. It uses
only open kernel sources and public hardware documentation: **no Ubiquiti binary, no
Cavium SDK**.

## Results

On an ERLite-3 (CN5020, 2 × 500 MHz):

| metric | OpenWrt, best software tuning | **octeon-flowtable** | EdgeOS vendor offload |
|---|---|---|---|
| single-flow TCP NAT | 764 Mbit/s | **932 Mbit/s** | 940 Mbit/s |
| multi-flow TCP NAT | 941 Mbit/s | **935 Mbit/s** | 563 Mbit/s |
| UDP-64 NAT | 73k pps | **431k pps** | 247–431k pps |
| RTT under load | 6.1 ms | **2.1 ms** | 2.6 ms |

On par with the vendor offload, with 5.9× the small-packet rate of the best software
setup. A USG-3P owner measured 927-939 Mbit/s NAT ([#20](../../issues/20)). Method
and full matrix: [`docs/PROJECT-OUTCOME.md`](docs/PROJECT-OUTCOME.md).

## Get it: prebuilt images

Each [release](../../releases) ships ready-to-flash OpenWrt images for both devices,
built by CI from this repo. The kernel carries the hook patch and the CN5020 tuning,
and the offload module is preinstalled. Three variants:

- **lean** — offload + `conntrack`/`tcpdump`; a clean base for your own packages.
- **router** — lean + LuCI web UI + WireGuard.
- **dpi** — router + application classification (flowclassd) and a traffic page per
  client and app (trafficd, at `/traffic/`; no login, see the
  [privacy note](src/trafficd/README.md)).

Asset names start with the variant and contain the device: `ubnt_edgerouter-lite` or
`ubnt_unifi-usg`. Verify the image against its `sha256sums-<variant>.txt`.

1. **Install:** write the USB stick, or `sysupgrade` from a running OpenWrt; U-Boot/TFTP
   lets you try it without flashing. See
   [`docs/INSTALLING.md`](docs/INSTALLING.md). Both devices boot from an internal
   USB stick, not through a web upgrade.
2. **Turn on hardware offload** (it is not enabled by default): set
   `option flow_offloading '1'` and `option flow_offloading_hw '1'` in
   `/etc/config/firewall`, then `fw4 reload`. Check with
   `grep HW_OFFLOAD /proc/net/nf_conntrack`.
3. **Upgrade later** with a normal `sysupgrade` that keeps your settings:
   [upgrading between releases](docs/INSTALLING.md#upgrading-from-an-earlier-octeon-flowtable-release).

> ⚠ **Unofficial community images for end-of-life hardware — flash at your own risk.**
> Recovery over U-Boot/TFTP is described in [`docs/INSTALLING.md`](docs/INSTALLING.md).

## What it accelerates

- IPv4 and IPv6, NAT and routing.
- 802.1Q VLANs (retag, pop, push) and QinQ (two tags), including router-on-a-stick.
- PPPoE encap/decap, also PPPoE over VLAN, IPv4 and IPv6.
- Per-flow byte counters fed back to conntrack, a global hardware counter, and an
  optional tail-drop AQM on the transmit queues (bufferbloat 54 ms → 4 ms at equal
  throughput).

All of it is verified on hardware, at 864-939 Mbit/s depending on the path (details in
[`docs/FUTURE-WORK.md`](docs/FUTURE-WORK.md)).

**Limits:** the hardware parses at most two VLAN tags; the flowtable offloads
TCP/UDP/GRE only; IPv6 extension headers take the slow path. The PPPoE fast path uses
the port MTU minus 8 (1492), so a lower MTU on the `pppoe` device is not honoured.
Transit VPN traffic (WireGuard, IPsec NAT-T) is offloaded as UDP; terminating a VPN on
the router is crypto, a separate project scoped in
[`docs/COP2-CRYPTO-SCOPING.md`](docs/COP2-CRYPTO-SCOPING.md).

**Tuning in the images:** `CVMSEG_SIZE=2`, no ILM, `receive_group_order=1` (spreads
receive work across both cores in hardware), and OpenWrt's packet steering off by
default (it would pull all slow-path work onto one core). Background:
[`docs/BUILDING.md`](docs/BUILDING.md).

## Build it yourself

1. Apply [`src/staging-patches/120-octeon-flowtable-hooks.patch`](src/staging-patches/120-octeon-flowtable-hooks.patch)
   to the OpenWrt octeon kernel (`target/linux/octeon/patches-6.18/`).
2. Add the `kmod-octeon-flowtable` package from [`package/`](package/), or build the
   module directly: `cd src/octeon_flowtable && make octeon OWRT=/path/to/openwrt`.
3. Apply the kernel and cmdline tuning above.

Step by step: [`docs/BUILDING.md`](docs/BUILDING.md). The CI build is pinned
(OpenWrt `382a2109`, kernel 6.18.60, pinned feeds); its configuration is in
[`ci/`](ci/). Pushing a `v*` tag builds and publishes a release; `workflow_dispatch`
builds without publishing.

## Testing

- [`src/octeon_flowtable/tests/regression.sh`](src/octeon_flowtable/tests/regression.sh):
  a 14-check regression suite run from a bench host against the router (about
  8 minutes, exit code = number of failures). It covers both VLAN encodings, TCP and
  UDP in both directions at line rate, stale-entry eviction, fw4 reload churn, orphan
  GC, link flaps and idle settle. It proves fast-path use from the driver's `tx_ok`
  counter rather than from throughput: on an idle router the software path can reach
  line rate too.
- [`tests/pppoe-isp.sh`](src/octeon_flowtable/tests/pppoe-isp.sh) turns the bench host
  into a PPPoE ISP for the PPPoE fast path.
- [`tests/l2_xform_test.sh`](src/octeon_flowtable/tests/l2_xform_test.sh) checks every
  VLAN/QinQ/PPPoE rewrite byte for byte on the host, using the driver's own code.

## Optional: DPI and traffic analysis

[flowclassd](src/flowclassd/README.md) names each flow's application with nDPI before
it is offloaded, and [trafficd](src/trafficd/README.md) shows traffic per client and
application plus an uplink graph. Both are in the `dpi` image, or add them to your own
build.

## Repository layout

```
src/octeon_flowtable/        the kernel module (+ tests/)
src/staging-patches/         the octeon_ethernet hook patch
package/octeon-flowtable/    OpenWrt kmod package (init script, UCI config)
src/flowclassd, src/trafficd, package/{flowclassd,trafficd,luci-app-trafficd}, src/fw4-patches
                             optional DPI and traffic page (dpi image)
ci/                          pinned CI build configuration
docs/                        design, hardware model, build/install guides, outcome
prompts/                     runbooks (build, deploy, EdgeOS→OpenWrt config migration)
```

## Status

Developed and bench-tested on the
[ERLite-3](https://openwrt.org/toh/ubiquiti/edgerouter_lite); one runs a home network
in production. The
[USG-3P](https://openwrt.org/toh/ubiquiti/unifi_security_gateway) is community-tested
([#20](../../issues/20)); we have no USG ourselves. The CN50xx is a 2008-era part, long
discontinued: this exists because it is a tractable hardware fast-path target on cheap
silicon. The hook relies on OpenWrt's staging `octeon_ethernet` driver; if OpenWrt
replaces it (e.g. with octeon_pip), the hooks need porting. Open items are listed in
[`docs/FUTURE-WORK.md`](docs/FUTURE-WORK.md).

## Community

Questions, hardware quirks, ports to other Octeon chips? Issues and PRs are welcome,
and there is a **#octeon-flowtable** channel on Discord:
**[discord.gg/vbNaQRQ4cs](https://discord.gg/vbNaQRQ4cs)**. Longer notes live in the
[project wiki](../../wiki).

## License

GPL-2.0 (it's a Linux kernel module), see [`LICENSE`](LICENSE). The optional flowclassd
is GPL-2.0-or-later, because it links libndpi (LGPL-3.0-or-later).
