# Small Business Network Infrastructure

**Author:** Joe Tobin  
**Environment:** Cisco Packet Tracer  
**Organization:** Northstar Technologies (Simulated)

## Project Overview
## Project Resources

| Resource | Description |
| --- | --- |
| [Packet Tracer Simulation](packet-tracer/) | Download and inspect the network simulation |
| [Router Configuration](configurations/R1-EDGE.txt) | Cisco 1941 IOS configuration |
| [Switch Configuration](configurations/SW1-CORE.txt) | Cisco 2960 IOS configuration |
| [Implementation Screenshots](screenshots/) | Configuration and security testing evidence |

This project demonstrates the design, implementation, security, and troubleshooting of a simulated small business network.

The infrastructure supports separate employee, IT, and server networks while providing centralized network services, external connectivity, and access control restrictions.

The objective was to develop practical networking and cybersecurity skills applicable to enterprise IT environments.

## Technologies Implemented

- Cisco IOS
- IPv4 addressing and subnetting
- VLAN segmentation
- IEEE 802.1Q trunking
- Router-on-a-Stick inter-VLAN routing
- DHCP
- DNS
- HTTP services
- Network Address Translation (NAT)
- Port Address Translation (PAT)
- Standard and extended Access Control Lists (ACLs)
- ICMP-based network diagnostics

## Network Architecture

<img width="653" height="764" alt="image" src="https://github.com/user-attachments/assets/026a6b5c-8895-4274-98a7-8a838b50eee2" />

The network consists of eight devices:

- One Cisco 1941 edge router
- One Cisco 2960 core switch
- Four employee and IT workstations
- One internal server
- One simulated external server

## IP Addressing and VLAN Design

| VLAN | Department | Subnet | Default Gateway |
|---|---|---|---|
| 10 | Employees | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 |

The simulated external network uses 203.0.113.0/24.

## Network Services

- Centralized DHCP for employee and IT workstations
- Static addressing for infrastructure and servers
- Internal DNS resolution
- Company intranet hosted at intranet.northstar.test
- PAT allowing all three internal subnets to share a simulated external IP address

## Security Implementation

An extended inbound ACL was implemented on the employee VLAN's router subinterface.

The security policy restricts employee traffic toward IT workstations while preserving essential network services.

A specific ICMP echo-reply exception allows IT personnel to initiate diagnostic pings toward employee workstations.

This implementation demonstrates network segmentation, basic access control, and least-privilege principles.

## Troubleshooting

### Incident 01 — Missing DHCP Binding

The router initially displayed only three DHCP bindings despite four configured workstations.

**Resolution:** Inspected the affected workstation's network configuration, released its DHCP lease, and requested a new lease.

**Verification:** All four DHCP bindings appeared following remediation.

**Root cause:** Undetermined.

### Incident 02 — IT Diagnostic Traffic Blocked

Following ACL implementation, IT workstations could not successfully ping employee workstations.

**Root cause:** A missing ICMP echo-reply permit entry caused return traffic to match the deny rule.

**Resolution:** Inserted the required permit entry before the deny rule using ACL sequence numbering.

**Verification:** IT-initiated pings succeeded while employee-initiated pings toward IT remained blocked.

## Validation Results

| Test | Result |
|---|---|
| Employee-to-employee connectivity | Passed |
| Employee-to-IT restriction | Passed |
| IT diagnostic connectivity | Passed |
| Internal server connectivity | Passed |
| Simulated external connectivity | Passed |
| DNS resolution | Passed |
| Internal website accessibility | Passed |
| DHCP address assignment | Passed |
| NAT/PAT translation | Passed |
| ACL configuration verification | Passed |

All ten final acceptance tests met their expected outcomes.

## Skills Demonstrated

- Network infrastructure design
- Cisco router and switch configuration
- Network segmentation
- Network service administration
- Network security policy implementation
- Systematic technical troubleshooting
- Configuration auditing
- Regression testing
- Technical documentation

## Project Limitations

This infrastructure was developed in Cisco Packet Tracer as an educational simulation rather than a production deployment.

The implemented ACL provides stateless IPv4 filtering and is not a replacement for a stateful enterprise firewall. The external network uses reserved documentation addresses to simulate external connectivity.

---

## Implementation Evidence

### VLAN Segmentation

Configured three separate VLANs for employees, IT personnel, and internal servers.

![VLAN Configuration](screenshots/vlan-configuration.png)

### 802.1Q Trunking

Configured a trunk link supporting VLANs 10, 20, and 30.

![Trunk Configuration](screenshots/trunk-configuration.png)

### Router Interface Configuration

Implemented router-on-a-stick using dedicated subinterfaces.

![Router Interfaces](screenshots/router-interfaces.png)

### Routing Table

Verified routing across all internal networks and the simulated external network.

![Routing Table](screenshots/routing-table.png)

### DHCP Services

Verified successful automatic IP address assignment for all four workstations.

![DHCP Bindings](screenshots/dhcp-bindings.png)

### NAT/PAT Implementation

Verified translation of internal private IPv4 addresses to a shared simulated external address.

![NAT Translations](screenshots/nat-translations.png)

### Internal Company Intranet

Implemented internal DNS and HTTP services for Northstar Technologies.

![Company Intranet](screenshots/company-intranet.png)

### Network Security

Implemented extended ACLs to restrict unauthorized employee traffic toward the IT department.

![Security ACL](screenshots/security-acl.png)

### Security Testing

#### Permitted Traffic: IT to Employee

IT personnel can successfully perform diagnostic pings toward employee workstations.

![Permitted Traffic](screenshots/security-permitted.png)

#### Denied Traffic: Employee to IT

Employee-initiated pings toward IT workstations are successfully blocked.

![Denied Traffic](screenshots/security-denied.png)
