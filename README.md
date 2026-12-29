# Two-Subnet Network Lab (Cisco Packet Tracer)

A small network with two LANs connected by one Cisco router. I built it to practice IP addressing, routing between subnets, and switch management.

**Result:** a PC on `192.168.1.0/24` can reach a PC on `192.168.2.0/24` through the router with 0% packet loss.

![Network topology](Topology.png)

## Skills practiced

- IPv4 addressing and default gateways
- Routing between directly connected networks
- Switch management with a VLAN 1 interface (SVI)
- Cisco IOS command line
- Troubleshooting with `ping`, `ipconfig`, and `show` commands

## Devices

| Device | Label in diagram | Model | Hostname |
|---|---|---|---|
| Router | Router0 | PT8200 | MainRouter1 |
| Switch, LAN 1 | Switch0 | Cisco 2960-24TT | Switch1 |
| Switch, LAN 2 | Switch1 | Cisco 2960-24TT | Switch2 |
| PC on LAN 1 | PC1 | Packet Tracer PC | N/A |
| PC on LAN 2 | PC0 | Packet Tracer PC | N/A |

## IP addressing

| Device | Interface | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|
| MainRouter1 | G0/0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| MainRouter1 | G0/0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| Switch1 | VLAN 1 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| Switch2 | VLAN 1 | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |
| PC on LAN 1 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC on LAN 2 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |

## Configuration

**Router**

```
hostname MainRouter1
interface g0/0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface g0/0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
```

**Switch1** (Switch2 is the same, using `192.168.2.2` and gateway `192.168.2.1`)

```
hostname Switch1
interface vlan 1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.1.1
```

## Testing

| Test | Result |
|---|---|
| Switch2 to its gateway, `192.168.2.1` | Passed (first ping timed out during ARP) |
| LAN 1 PC to Switch1, `192.168.1.2` | Passed |
| LAN 1 PC to LAN 2 PC, `192.168.2.10` | Passed, 4 of 4 replies, TTL 127 |

The TTL of 127 shows that the reply crossed one router: the PC started it at 128 and the router lowered it by 1.

![Successful ping between subnets](ping-test.png)

## Problems and fixes

**1. The router started in ROMMON mode**
- **Symptom:** the prompt was `rommon 1 >` instead of `Router>`.
- **What it means:** ROMMON is the router's recovery mode. The router was on, but IOS wasn't loaded, so none of the normal commands worked.
- **Fix:**
  1. Listed the files in flash to make sure the IOS image was still there. It was: `c8000be-mono-universalk9.17.06.03a.SPA.pkg`.
     ```
     rommon 2 > dir flash:
     ```
  2. Booted IOS from ROMMON.
     ```
     rommon 3 > boot
     ```
  3. Waited for IOS to load and the normal `Router>` prompt to appear, then started the configuration.

**2. Duplicate IP address**
- **Symptom:** `%IP-4-DUPADDR: Duplicate address 192.168.1.1 on Vlan1`
- **Cause:** I gave the switch the same IP as the router.
- **Fix:** changed the switch to `192.168.1.2`.

## What I learned

- **Default gateway:** it has to be the IP address of the router port connected to that network. When a device needs to send packets to another network, it sends them to the default gateway first.
- **Same gateway for the whole network:** the switch and the computers connected to it all use that same default gateway.
- **ROMMON:** this is the router's recovery mode. If a router starts there, I can check that the IOS image is in flash and boot it from there.

## How to run it

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Download `SimpleTracer.pkt` from this repo and open it.
3. On PC1, go to **Desktop > Command Prompt** and run `ping 192.168.2.10`.
