# Day 25 – DHCP Snooping Fundamentals

## Overview

This lab demonstrates how to configure **DHCP Snooping** on a Cisco Layer 2 switch to protect a network against rogue DHCP servers.

DHCP Snooping allows DHCP server messages only through trusted switch interfaces while blocking unauthorized DHCP server responses from untrusted interfaces.

## Objectives

- Understand the purpose of DHCP Snooping.
- Configure DHCP Snooping globally.
- Enable DHCP Snooping on VLAN 1.
- Configure trusted and untrusted switch ports.
- Simulate a rogue DHCP server.
- Verify legitimate DHCP operation.
- Inspect the DHCP Snooping binding table.

## Network Topology

### Devices

| Device | Role | IP Address |
|---|---|---|
| Switch | Cisco 2960 Layer 2 switch | N/A |
| DHCP-SERVER | Legitimate DHCP server | 192.168.25.2 |
| ROGUE-DHCP | Unauthorized DHCP server | 192.168.25.3 |
| PC1 | DHCP client | Dynamically assigned |

### Switch Port Connections

| Switch Port | Connected Device | DHCP Snooping Status |
|---|---|---|
| Fa0/1 | DHCP-SERVER | Trusted |
| Fa0/2 | ROGUE-DHCP | Untrusted |
| Fa0/3 | PC1 | Untrusted |

### Network Addressing

- Network: `192.168.25.0/24`
- Legitimate DHCP pool: `LAN_POOL`
- Legitimate DHCP starting address: `192.168.25.100`
- Rogue DHCP pool: `ROGUE_POOL`
- Rogue DHCP starting address: `192.168.25.200`
- VLAN: `1`

## Part 1 – Configure the Legitimate DHCP Server

The legitimate DHCP server was configured with:

- Static IP: `192.168.25.2`
- Subnet Mask: `255.255.255.0`
- DHCP Pool: `LAN_POOL`
- Starting IP: `192.168.25.100`
- Default Gateway: `0.0.0.0`
- DNS Server: `0.0.0.0`

**Packet Tracer Note:** The default `serverPool` interfered with address allocation. Its maximum number of users was changed to `0` to prevent it from assigning addresses instead of the intended `LAN_POOL`.

## Part 2 – Configure the Rogue DHCP Server

The rogue DHCP server was configured with:

- Static IP: `192.168.25.3`
- Subnet Mask: `255.255.255.0`
- DHCP Pool: `ROGUE_POOL`
- Starting IP: `192.168.25.200`
- Default Gateway: `192.168.25.254`

The rogue server was intentionally configured to provide incorrect network settings.

## Part 3 – Test DHCP Without Protection

Before enabling DHCP Snooping, the legitimate DHCP service was temporarily disabled.

PC1 successfully received an address from the rogue server:

- IPv4 Address: `192.168.25.200`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.25.254`

This demonstrated how a rogue DHCP server can distribute unauthorized network configuration to clients.

## Part 4 – Enable DHCP Snooping

The following commands enabled DHCP Snooping globally and on VLAN 1:

```cisco
enable
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
end
```

## Part 5 – Configure the Trusted Interface

Only the interface connected to the legitimate DHCP server was configured as trusted.

```cisco
configure terminal
interface fastEthernet 0/1
ip dhcp snooping trust
end
```

The remaining interfaces were left untrusted by default.

## Part 6 – Verify DHCP Snooping Configuration

Command:

```cisco
show ip dhcp snooping
```

Verified configuration:

| Interface | Trusted Status |
|---|---|
| FastEthernet0/1 | Yes |
| FastEthernet0/2 | No |
| FastEthernet0/3 | No |

DHCP Snooping was enabled on VLAN 1.

## Part 7 – Test Rogue DHCP Protection

To isolate the rogue DHCP server, the legitimate DHCP service was temporarily disabled again.

On PC1:

```cmd
ipconfig /release
ipconfig /renew
```

Result:

```text
DHCP Request Failed
```

**Expected behavior achieved:** The rogue DHCP server's responses were blocked because they arrived through the untrusted Fa0/2 interface.

## Part 8 – Verify Legitimate DHCP Operation

The legitimate DHCP service was turned back on.

PC1 renewed its DHCP lease successfully.

Verified output:

| Field | Result |
|---|---|
| IPv4 Address | 192.168.25.100 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 0.0.0.0 |
| DHCP Server | 192.168.25.2 |

This confirmed that DHCP Snooping did not interfere with the legitimate DHCP server.

## Part 9 – Verify DHCP Snooping Binding Table

Command:

```cisco
show ip dhcp snooping binding
```

Verified binding:

| Field | Result |
|---|---|
| MAC Address | 00:07:EC:26:EB:89 |
| IP Address | 192.168.25.100 |
| Lease | 86400 seconds |
| Type | dhcp-snooping |
| VLAN | 1 |
| Interface | FastEthernet0/3 |

Total number of bindings: `1`

## Part 10 – Save Configuration

Saved the switch configuration:

```cisco
copy running-config startup-config
```

Saved the Packet Tracer project:

`Day-25-DHCP-Snooping-Fundamentals.pkt`

## Key Takeaways

1. DHCP Snooping protects networks against rogue DHCP servers.
2. Trusted interfaces allow DHCP server responses.
3. Untrusted interfaces block unauthorized DHCP server messages.
4. DHCP Snooping can be enabled globally and selectively on VLANs.
5. The DHCP Snooping binding table records client MAC addresses, assigned IP addresses, VLANs, and switch interfaces.
6. Legitimate DHCP services continue operating when trusted interfaces are configured correctly.

## Lab Status

**Completed – Day 25: DHCP Snooping Fundamentals**

Successfully configured and tested DHCP Snooping using Cisco Packet Tracer.
