# Destination NAT (DNAT) for a Server Using Palo Alto Firewall

> Network Security and Firewall Configuration Project
> GLA University, B.Tech Computer Science | Computer Networks / Network Security | 2026-27

Publish an internal server (`192.168.10.2`) to the WAN through a public IP (`100.1.1.100`) using **Destination NAT** on a **Palo Alto Networks (PAN-OS)** firewall, while keeping security policies, profiles and logging in place.

```
100.1.1.100  ──(DNAT)──►  192.168.10.2
```

---

## Table of Contents

- [Overview](#overview)
- [Network Topology](#network-topology)
- [IP and Interface Plan](#ip-and-interface-plan)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Testing and Verification](#testing-and-verification)
- [Troubleshooting](#troubleshooting)
- [Security Considerations](#security-considerations)
- [Limitations](#limitations)
- [Future Scope](#future-scope)
- [Repository Contents](#repository-contents)
- [Team](#team)
- [References](#references)

---

## Overview

Servers inside an organization use private IP addresses (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) that are not routable on the public Internet. To let external users reach such a server, the firewall must translate a public address to the server's private address.

This project configures a Palo Alto firewall so that:

- External clients connect to the public IP **`100.1.1.100`**.
- The firewall rewrites the **destination** address to **`192.168.10.2`**.
- A security policy decides whether the translated traffic is allowed.
- Sessions and traffic logs are used to verify the result.

### Objectives

1. Understand NAT, Destination NAT, and private vs public addressing.
2. Configure DNAT on a Palo Alto firewall.
3. Configure the security policy that permits the published service.
4. Test connectivity and verify that translation is happening.
5. Understand the security implications of publishing an internal server.

---

## Network Topology

```
        ┌─────┐
        │ ISP │
        └──┬──┘
       e0/0 │ 100.1.1.2
            │
        WAN-ZONE
            │ eth1/2  100.1.1.1
     ┌──────┴───────┐  eth1/1               e0/0
     │  Palo Alto   ├─────────────────────────────┐
     │   Firewall   │  192.168.10.1   DMZ-ZONE    │ 192.168.10.2
     └──────────────┘                         ┌───┴────┐
                                              │ Server │
                                              └────────┘
```

---

## IP and Interface Plan

| Device / Interface | Zone | IP Address | Purpose |
|---|---|---|---|
| ISP `e0/0` | - | `100.1.1.2` | Upstream / external side |
| Firewall `ethernet1/2` | `WAN-ZONE` | `100.1.1.1` | External-facing interface |
| Firewall `ethernet1/1` | `DMZ-ZONE` | `192.168.10.1` | Internal-facing interface |
| Server `e0/0` | `DMZ-ZONE` | `192.168.10.2` | Real server address |
| NAT (public) address | `WAN-ZONE` | `100.1.1.100` | Address external clients connect to |

---

## How It Works

| | Source | Destination | Zone |
|---|---|---|---|
| **Arrives at firewall** | Client IP | `100.1.1.100` | `WAN-ZONE` |
| **Leaves toward server** | Client IP (unchanged) | `192.168.10.2` | `DMZ-ZONE` |

1. The client sends traffic to `100.1.1.100`.
2. The firewall matches the DNAT rule and rewrites the destination to `192.168.10.2`.
3. The security policy is evaluated; allowed traffic is forwarded to the server.
4. A session entry is created, so the server's reply is automatically reverse-translated.

**NAT and security policy are separate.** NAT only translates addresses; without a matching security rule the translated traffic is dropped.

---

## Requirements

**Hardware / virtual environment**

- Palo Alto firewall or VM-Series firewall
- Internal server and an external client system
- Connectivity between all devices

**Software**

- Palo Alto PAN-OS and a web browser for the management interface
- Server and client operating systems
- Test tools such as `ping`, `telnet`, `curl`, or a browser

---

## Configuration

### 1. Define address objects

| Name | Type | Value |
|---|---|---|
| `Public_IP` | IP Netmask | `100.1.1.100/32` |
| `Server_IP` | IP Netmask | `192.168.10.2/32` |

Use descriptive names and tags for auditing.

### 2. Configure the NAT policy

`Policies > NAT > Add`

| Field | Value |
|---|---|
| Source zone | `WAN-ZONE` |
| Destination zone | `WAN-ZONE` (the pre-NAT zone) |
| Destination address | `Public_IP` |
| Service | required service (e.g. `service-http` / `service-https`) |
| Translated packet: destination | Static IP `Server_IP` (add port translation if required) |

### 3. Create the security policy

`Policies > Security > Add`

| Field | Value |
|---|---|
| Source zone | `WAN-ZONE` |
| Destination zone | `DMZ-ZONE` (the post-NAT zone) |
| Source | `any` or approved external hosts |
| Destination address | `Public_IP` (the pre-NAT address) |
| Application / Service | only what the server needs |
| Action | Allow |
| Log setting | Log at session end (optionally session start) |
| Profiles | Antivirus, Vulnerability Protection (IPS), etc. |

> **Note:** PAN-OS evaluates security policy using the **pre-NAT IP address** and the **post-NAT zone**. A common mistake is entering the private server IP as the destination address in the security rule.

### 4. Commit

Click **Commit** and wait for the job to finish.

### Optional: CLI reference

Names below match this project; adjust to your environment.

```text
set address Public_IP ip-netmask 100.1.1.100/32
set address Server_IP ip-netmask 192.168.10.2/32

set rulebase nat rules DNAT-Server from WAN-ZONE to WAN-ZONE source any destination Public_IP service service-http destination-translation translated-address Server_IP

set rulebase security rules Allow-WAN-to-Server from WAN-ZONE to DMZ-ZONE source any destination Public_IP application web-browsing service application-default action allow log-end yes

commit
```

---

## Testing and Verification

| # | Test | Expected result |
|---|---|---|
| 1 | External connectivity | Client reaches `100.1.1.100` |
| 2 | NAT translation | Session shows `100.1.1.100` translated to `192.168.10.2` |
| 3 | Server response | Server receives the request and replies |
| 4 | Traffic logs | Source, destination, application, action and NAT details are logged |
| 5 | Application test | `http://100.1.1.100` (or `https://`) opens the server's page |

Useful PAN-OS CLI commands:

```text
show session all filter destination 100.1.1.100
show session id <session-id>
```

You can also use **Monitor > Traffic** and **Monitor > Session Browser** in the web interface, and packet capture for deeper debugging.

**Expected result:** public IP `100.1.1.100` successfully translates to private server IP `192.168.10.2`.

### Project Screenshots

All configuration and testing screenshots are available in this Google Drive folder:

**[View Screenshots on Google Drive](https://drive.google.com/drive/folders/1enM7g10gRyxoRBUcLQAWj6ACQqGYi8Hu?usp=sharing)**

---

## Troubleshooting

| Area | What to check |
|---|---|
| NAT rule | Correct addresses and zones; rule order (an earlier rule must not match first) |
| Security policy | An allow rule covers the translated traffic (pre-NAT address, post-NAT zone) |
| Routing | Firewall has a route to the server; no asymmetric return path |
| Server and port | Server is powered on and the service is listening on the expected port |
| Zones | Correct source and destination zones in both NAT and security rules |
| Logs | Traffic and system logs show whether traffic is denied or mistranslated |

---

## Security Considerations

- Expose only the required ports and applications (least privilege).
- Attach security profiles (AV, IPS) to the security rule.
- Log at session start and end; monitor and investigate suspicious traffic.
- Patch the server and keep the firewall updated.
- Use strong authentication and disable unnecessary services.
- Do not expose administrative access (SSH, RDP, management) to the Internet.

DNAT alone is **not** a complete security solution; the security policy and profiles provide the actual protection.

---

## Limitations

- The public IP must be routed toward the firewall.
- NAT does not replace security policy.
- Publishing a server increases its exposure to attack.
- Incorrect NAT or security rules can break connectivity.
- DNS configuration is needed if users connect by domain name.

---

## Future Scope

- HTTPS/SSL and SSL decryption
- URL filtering and threat prevention
- Application-based and user-based policies
- High availability
- Publishing multiple servers and port translation
- Monitoring, alerting and SIEM integration

---

## Repository Contents

Adjust this section to match what you upload.

```text
.
├── README.md
├── DNAT_Palo_Alto_Presentation.pptx      # Project presentation
├── Project_Synopsis_DNAT_PaloAlto.docx   # Project synopsis
├── DNAT_Palo_Alto_Firewall_Project_Updated.pdf
└── screenshots/                          # Key configuration and test evidence
```

The complete set of screenshots is also available on [Google Drive](https://drive.google.com/drive/folders/1enM7g10gRyxoRBUcLQAWj6ACQqGYi8Hu?usp=sharing).

---

## Team

| Name | Roll No. |
|---|---|
| Mohit Chahar | 2415000980 |
| Mehul Chaudhary | 2415500292 |
| Mohammad Irfan | 2415000977 |
| Mansi Maheswari | 2415000946 |
| Muskan Rawat | 2415001002 |

---

## References

- Palo Alto Networks, PAN-OS Documentation
- Palo Alto Networks, Network Address Translation Documentation
- Palo Alto Networks, Security Policy Documentation
- Computer networking and NAT fundamentals
