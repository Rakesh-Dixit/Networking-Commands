# 🌐 Comprehensive Networking & Linux Commands Guide

> **A practical reference and interview cheat-sheet for Cloud, DevOps, and Systems Engineers.**  
> Covers fundamentals (OSI, TCP/IP, DNS), essential Linux networking utilities, packet inspection, routing, subnetting, and real-world troubleshooting scenarios.

---

## 📌 Table of Contents
1. [Network Fundamentals](#1-network-fundamentals)
2. [Essential Linux Networking Commands](#2-essential-linux-networking-commands)
3. [Port & Connection Inspection](#3-port--connection-inspection)
4. [HTTP & Web Testing (cURL / wget)](#4-http--web-testing-curl--wget)
5. [Troubleshooting Workflow](#5-troubleshooting-workflow)
6. [Top Interview Questions](#6-top-interview-questions)

---

## 1. Network Fundamentals

- **OSI Model vs. TCP/IP Stack:** Understanding layers from Physical to Application.
- **DNS (Domain Name System):** Resolution flow, record types (`A`, `CNAME`, `MX`, `TXT`, `NS`), and TTL.
- **HTTP/HTTPS:** Status codes (2xx, 3xx, 4xx, 5xx), SSL/TLS handshake process, headers.
- **Subnetting & CIDR:** Network ID, Broadcast ID, Subnet Mask calculation (`/24`, `/16`, etc.).

---

## 2. Essential Linux Networking Commands

| Command | Description | Modern Alternative / Note |
| :--- | :--- | :--- |
| `ping google.com` | Checks ICMP connectivity to a remote server | - |
| `ip a` (or `ip addr`) | Shows IP addresses of all network interfaces | Replaces deprecated `ifconfig` |
| `ip route` | Displays the routing table | Replaces `route -n` |
| `traceroute google.com` | Tracks the path packets take to reaching a host | `mtr` for live interactive tracking |
| `nslookup domain.com` | Queries DNS servers for host IP mapping | `dig domain.com` (More detailed) |

---

## 3. Port & Connection Inspection

- **Check Active Listening Ports:**
  ```bash
  netstat -tulnp
  # OR using modern 'ss' tool:
  ss -tulnp
  Check Specific Port Connectivity:

Bash
nc -zv <host_or_ip> <port>
# Example:
nc -zv 10.0.0.4 22
4. HTTP & Web Testing (cURL / wget)
Fetch Web Page Content or Test Endpoint:

Bash
curl [https://example.com](https://example.com)
Fetch HTTP Headers Only (Great for debugging):

Bash
curl -I [https://example.com](https://example.com)
Download Files directly from Terminal:

Bash
wget [https://example.com/file.zip](https://example.com/file.zip)
5. Troubleshooting Workflow (Step-by-Step)
When a server or microservice cannot communicate:

Physical/Link Layer: ip link (Check if interface is UP).

IP/Routing Layer: ip a (Check assigned IP) & ip route (Check default gateway).

DNS Layer: dig google.com or nslookup google.com (Verify DNS resolution).

Transport Layer: nc -zv <ip> <port> or telnet <ip> <port> (Verify port reachable / firewall rules).

Application Layer: curl -iv https://<endpoint> (Inspect HTTP response & SSL certificates).

👨‍💻 Author & Connect
Author: Rakesh Kumar Dixit

LinkedIn: rakesh-dixit-devops


---

### 💡 Extra Pro-Tips for this Repository:

1. **Repository Description Field:**
   > `Comprehensive networking notes & cheatsheet covering TCP/IP, OSI, DNS, HTTP/HTTPS, routing, subnetting, and Linux troubleshooting commands for Cloud & DevOps Engineers.`
2. **Add Topics (Tags):**
   `networking`, `linux`, `devops`, `cloud`, `bash`, `troubleshooting`, `interview-prep`
