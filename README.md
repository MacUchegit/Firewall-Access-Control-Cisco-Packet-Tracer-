<img width="1536" height="1024" alt="ChatGPT Image Sep 20, 2025, 07_51_52 PM" src="https://github.com/user-attachments/assets/51d69538-6a5f-44e5-9345-f7b0063ffa03" />

# Firewall & Access Control (Cisco Packet Tracer)

---

## 1. Introduction

In modern networking, **firewalls and access control** play a vital role in protecting systems from unauthorized access, malware, and network attacks. A firewall acts as a **gatekeeper** between trusted internal networks and untrusted external networks, filtering traffic based on rules.

At the heart of firewall operation is the concept of **Access Control Lists (ACLs)**—rule sets that determine which traffic is permitted or denied. By implementing ACLs, organizations can allow essential services such as web browsing while blocking harmful or unnecessary services like unauthorized FTP access.

This project first introduces the **concept of firewalls and ACLs**, and then focuses on the **hands-on configuration of a firewall in Cisco Packet Tracer** to demonstrate how these security mechanisms are applied in practice.

---

## 2. Firewall Configuration (Cisco Packet Tracer)

### 2.1 Objective

The aim of this practical session is to design and configure a simple network in Cisco Packet Tracer where one router functions as a firewall. The firewall will control traffic between the internal and external networks using Access Control Lists (ACLs).

Specifically, the firewall will:

* Permit HTTP traffic (port 80) from the internal network to external servers.
* Deny FTP traffic (port 21) originating from external sources to internal hosts.

This configuration simulates how an organization might restrict unwanted services while allowing legitimate communication.

---

### 2.2 Network Topology Design

<img width="1353" height="487" alt="correct router setup" src="https://github.com/user-attachments/assets/33738733-9ddc-448e-baff-bb55a0c99a5d" />

The network consists of:

* One Router (Firewall) – separating internal and external networks.
* Two Switches – one for the internal LAN, one for the external LAN.
* Multiple PCs/Servers – internal hosts, external hosts, and a server offering HTTP and FTP services.

**Diagram (Textual Representation):**

* Internal PC/server: 192.168.1.0/24
* Router Inside Interface (G0/0/0): 192.168.1.1
* Router Outside Interface (G0/0/1): 192.168.2.1
* External Server: 192.168.2.2
* External PC: 192.168.2.3

---

### 2.3 Step-by-Step Configuration

**Step 1: Configure Router Interfaces**

```
Firewall-R1>enable
Firewall-R1#config t
Firewall-R1(config)#int Gig0/0/0
Firewall-R1(config-if)#ip address 192.168.1.1 255.255.255.0
Firewall-R1(config-if)#no shutdown
Firewall-R1(config)#int Gig0/0/1
Firewall-R1(config-if)#ip address 192.168.2.1 255.255.255.0
Firewall-R1(config-if)#no shutdown
```

<img width="816" height="117" alt="router config1" src="https://github.com/user-attachments/assets/d56ad003-5c5f-48f5-b740-16fec4c7aa21" />

<img width="880" height="153" alt="route config2" src="https://github.com/user-attachments/assets/8c8858f2-e3ca-447a-9dc1-de53ca19c29b" />

✅ At this stage, both internal and external PCs can ping each other through the router.

---

**Step 2: Configure End Devices (PCs and Server)**

* Internal PCs: 192.168.1.10, 192.168.1.11 → GW: 192.168.1.1

<img width="904" height="330" alt="1" src="https://github.com/user-attachments/assets/76929a27-c09a-4a89-9a7b-b7afad4e316d" />

**server**

<img width="895" height="316" alt="2" src="https://github.com/user-attachments/assets/71d21b07-ac0d-4357-823b-9e3ffde5c7b2" />

* External Server: 192.168.2.2 → GW: 192.168.2.1, Services: HTTP & FTP enabled

<img width="876" height="335" alt="4" src="https://github.com/user-attachments/assets/c906a37b-8e0b-40bd-8f85-005cf656bf8d" />

* External PC: 192.168.2.3 → GW: 192.168.2.1

<img width="880" height="347" alt="3" src="https://github.com/user-attachments/assets/00f2ddd0-f9c8-4921-b296-7943c532de3b" />

---

**Step 3: Create Firewall ACL Rules**

```
access-list 100 permit tcp 192.168.1.0 0.0.0.255 host 192.168.2.2 eq 80
access-list 100 deny tcp 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255 eq 21
access-list 100 permit ip any any
```
<img width="833" height="70" alt="rules 1" src="https://github.com/user-attachments/assets/e9d59844-7cb4-4077-94ff-6d461d43bda5" />

---

**Step 4: Apply ACL to Router Interfaces**

```
int Gig0/0/0
 ip access-group 100 out

int Gig0/0/1
 ip access-group 100 in
```

✅ The router is now acting as a firewall.

---

### 2.4 Testing the Firewall Configuration

* **Test 1: Internal PC → External Server (HTTP Allowed)**
  ✅ Webpage loads successfully.

<img width="1639" height="431" alt="PC1 to external network" src="https://github.com/user-attachments/assets/5935522b-b15e-498c-8903-4e57f1e24077" />

* **Test 2: External PC → Internal Network (FTP Denied)**
  ❌ Connection fails (FTP blocked).

<img width="863" height="129" alt="ftp test" src="https://github.com/user-attachments/assets/5e911bf9-45cd-4004-b788-9568df4ba3e3" />

* **Test 3: General Connectivity**
  ✅ Ping works between internal and external networks.

<img width="828" height="255" alt="ping" src="https://github.com/user-attachments/assets/bebf8711-7681-49ae-910e-2f0f1b763b96" />


---

### 2.5 ACL Documentation

| Rule No. | ACL Statement                                                              | Explanation                                                    |
| -------- | -------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 1        | access-list 100 permit tcp 192.168.1.0 0.0.0.255 host 192.168.2.2 eq 80    | Allows HTTP traffic from internal users to the external server |
| 2        | access-list 100 deny tcp 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255 eq 21 | Blocks FTP connections from external sources to internal hosts |
| 3        | access-list 100 permit ip any any                                          | Ensures other general traffic (ping, DNS, etc.) is not blocked |

---

### 2.6 Results Summary

* Internal users can browse external web services (HTTP allowed).
* FTP attacks from external hosts are denied.
* General network connectivity is maintained.

---

### 2.7 Recommendations

* Refine ACLs (avoid broad `permit ip any any`).
* Implement logging (`log` keyword).
* Use extended ACLs for additional services like Telnet, SMTP.
* Upgrade to a Stateful or Next-Gen Firewall in real deployments.
