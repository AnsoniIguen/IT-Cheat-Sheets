# Network Cheat Sheet

## Troubleshooting Steps

```
1. ping target              → connectivity OK?
2. traceroute / tracert     → where does it break?
3. nslookup / dig           → DNS resolves?
4. telnet host port         → port open?
5. Check firewall rules     → traffic allowed?
6. Check logs               → what does the server say?
```

## Cisco CLI Basics

```
enable                              # Privileged mode
configure terminal                  # Config mode
show running-config                 # Current config
show interfaces status              # Interface summary
show ip interface brief             # IP overview
show vlan brief                     # VLAN list
show mac address-table              # MAC table
show ip route                       # Routing table
show cdp neighbors                  # Connected devices
copy running-config startup-config  # Save config
```

## VLAN & Switching

```
vlan 100
  name SERVERS
interface GigabitEthernet0/1
  switchport mode access
  switchport access vlan 100
interface GigabitEthernet0/24
  switchport mode trunk
  switchport trunk allowed vlan 100,200
```

## Subnetting Quick Reference

| CIDR | Mask            | Hosts |
|------|-----------------|-------|
| /24  | 255.255.255.0   | 254   |
| /25  | 255.255.255.128 | 126   |
| /26  | 255.255.255.192 | 62    |
| /27  | 255.255.255.224 | 30    |
| /28  | 255.255.255.240 | 14    |
| /29  | 255.255.255.248 | 6     |
| /30  | 255.255.255.252 | 2     |

## Common Ports

| Port  | Service       |
|-------|---------------|
| 22    | SSH           |
| 53    | DNS           |
| 80    | HTTP          |
| 443   | HTTPS         |
| 3389  | RDP           |
| 3306  | MySQL         |
| 1521  | Oracle        |
| 5432  | PostgreSQL    |
| 445   | SMB           |
| 389   | LDAP          |
| 636   | LDAPS         |

## Wireshark Filters

```
ip.addr == 192.168.1.10             # Traffic from/to IP
tcp.port == 443                     # HTTPS traffic
http.request.method == "POST"       # HTTP POST requests
dns                                 # DNS queries
tcp.flags.syn == 1                  # SYN packets (new connections)
tcp.analysis.retransmission         # Retransmissions (problems)
!(arp or dns)                       # Exclude noise
```

## DNS

```bash
nslookup domain.com                 # Basic lookup
nslookup -type=MX domain.com       # Mail records
dig domain.com ANY                  # All records
dig +short domain.com              # Quick answer
```
