# Clos lab with Containerlab

This lab is for studying how a leaf-spine fabric carries traffic between dual-homed servers and learns a default route from the WAN edge. Containerlab runs the setup without physical switches using container.

## Topology and design

There are two Arista cEOS spines (`sp1` and `sp2`), four access leaves (`lf1` to `lf4`), two border leaves (`bl1` and `bl2`), four Linux servers, and an FRRouting router (`wan`) for upstream. Each leaf connects to both spines so it still has a path into the fabric if one spine link goes down.

The underlay uses IPv4 eBGP to distribute loopback routes over point-to-point links. The leaves can forward traffic through both spines using equal-cost multipath (ECMP). BFD helps BGP detect a forwarding failure quickly compared with using default BGP timeout.

Separate eBGP sessions between loopbacks carry EVPN routes, keeping tenant reachability out of the underlay routing table. The spines pass EVPN routes between leaves. The access and border leaves terminate the VXLAN tunnels.

Each server has two links in an LACP bond (`bond0`), one to each leaf in its pair. The leaves use a shared LACP system ID toward the server and advertise the same EVPN Ethernet Segment Identifier (ESI) to the fabric. The server can use both links and stay connected through either leaf if the other path goes down.

Both leaf pairs have a server in each VLAN. That gives the lab traffic to bridge across the fabric within one VLAN and traffic to route between VLANs. Each access leaf has the same anycast gateway for a given VLAN, so traffic can use a local gateway on either leaf. Both VLANs belong to `TENANT-A`, which uses Layer 3 VNI `50001` for routed VXLAN traffic.

| VLAN | VXLAN VNI | Anycast gateway | Servers on `lf1` / `lf2` | Servers on `lf3` / `lf4` |
| --- | --- | --- | --- | --- |
| 10 (`TENANT-A-WEB`) | `10010` | `192.168.10.1/24` | `server1` (`192.168.10.11/24`) | `server3` (`192.168.10.12/24`) |
| 20 (`TENANT-A-APP`) | `10020` | `192.168.20.1/24` | `server2` (`192.168.20.11/24`) | `server4` (`192.168.20.12/24`) |

The FRRouting node stands in for an upstream router so the lab can show how a default route enters a tenant VRF. Both border leaves peer with `wan` over VLAN 100 inside `TENANT-A`. Their policy sends the server subnets to FRR and accepts only a default route in return. Currently, this lab doesn't provide Internet access to the tenant.

[clos.clab.yml](clos.clab.yml) defines the wiring and sets up the Linux bonds and the WAN VLAN interfaces. The cEOS and FRR startup configs are in [cfg/](cfg/). To see the wiring in VS Code, open the topology with [Graph with TopoViewer](https://containerlab.dev/manual/gui/vsc-extension/#work-with-topology-files). The [annotations file](clos.clab.yml.annotations.json) stores the diagram layout and isn't needed for deployment.

## Requirements

- Suggested minimum for the full lab: 4 CPU cores and 16 GB of RAM.
- A Linux host or VM with [Docker Engine](https://docs.docker.com/engine/install/) running and `sudo` access. The host kernel needs bonding, 802.1Q VLANs, VRFs and IPv4 multipath routing enabled. Leave enough disk space for the container images and lab files.
- [Containerlab](https://containerlab.dev/install/) 0.83.0 or newer is recommended for the [FRR startup fix](https://github.com/srl-labs/containerlab/pull/3555). The topology needs at least [0.81.0](https://containerlab.dev/rn/0.81/#removed-node-extras) for the `daemons` setting on `wan`.
- Arista cEOS-Lab `4.36.2F` for your host architecture. Sign in to [Arista Software Downloads](https://www.arista.com/en/support/software-download) to get the archive. It isn't included in this repo.
- Access to `quay.io` and `ghcr.io` on the first deploy unless `quay.io/frrouting/frr:containerlab-10.7.1` and `ghcr.io/srl-labs/network-multitool:latest` are already in Docker's local image store.

The cEOS configs use Containerlab's [default management ranges](https://containerlab.dev/manual/network/#default-settings): `172.20.20.0/24` and `3fff:172:20:20::/64`. Use a host where those ranges don't overlap an existing network.

## Run the lab

Before deploying, follow the [cEOS image import instructions](https://containerlab.dev/manual/kinds/ceos/#getting-arista-ceos-image) on the lab host. Use the exact tag `localhost/ceos:4.36.2F` so it matches `clos.clab.yml`. The `localhost/` prefix doesn't require a local registry.

From the directory containing `clos.clab.yml` on the lab host, deploy the lab and check its container list:

```sh
sudo containerlab deploy -t clos.clab.yml
sudo containerlab inspect -t clos.clab.yml
```

Containerlab loads the startup configs and runs the interface setup in the topology. Once the 13 containers are running, give BGP and LACP time to come up before checking traffic.

### If deployment times out

If deployment times out while nodes are starting, retry with [`--max-workers`](https://containerlab.dev/cmd/deploy/#max-workers) set to 4. This limits parallel container and link creation to reduce load on the host during startup.

```sh
sudo containerlab deploy -t clos.clab.yml --max-workers 4
```

## Checks

Run each check from an SSH or console session on the named node.

From `server1`, ping a server on the same VLAN and one on a different VLAN. Both destinations are on the other leaf pair. The first ping tests Layer 2 forwarding across VXLAN within VLAN 10. The second tests routing between VLANs in `TENANT-A`.

```sh
ping -c 3 192.168.10.12
ping -c 3 192.168.20.12
```

At the EOS CLI prompt on `lf1`, check the control plane:

```text
show ip bgp summary
show bgp evpn summary
show ip route vrf TENANT-A
```

The first two commands check the IPv4 underlay and EVPN sessions to both spines. In the tenant routing table, look for `0.0.0.0/0` learned through the border leaves.

```text
show bgp vrf TENANT-A summary
```

### TCP throughput with iperf3

The [Linux server image](https://github.com/srl-labs/network-multitool/blob/main/Dockerfile) includes `iperf3`. This test sends TCP traffic from `server1` to `server4` across the fabric from VLAN 10 to VLAN 20.

In a shell on `server4`, start the listener on its tenant address. It exits after one test.

```sh
iperf3 -s -B 192.168.20.12 -1
```

Leave that session open. In a separate shell on `server1`, run the client for ten seconds.

```sh
iperf3 -c 192.168.20.12 -B 192.168.10.11 -t 10
```

The final `receiver` line shows the throughput delivered to `server4`. Start the listener again before repeating the test.

## Remove the lab

```sh
sudo containerlab destroy -t clos.clab.yml
```

To start fresh from the checked-in configs next time, add `--cleanup`. That also removes the generated `clab-clos/` directory, so copy out any device changes you want to keep first.

## Screenshots

### Topology

![Clos topology in TopoViewer](screenshots/topology.png)

### EVPN on lf1

![EVPN sessions and the TENANT-A routing table on lf1](screenshots/evpn.png)

### iperf3

[iperf3 test recording (WebM)](screenshots/iperf3.webm)
