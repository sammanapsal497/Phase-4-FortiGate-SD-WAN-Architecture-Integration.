# 🌐 Phase 4 FortiGate SD-WAN Architecture Integration

## 📋 Project Overview
This project represents the production evolution of an enterprise branch topology, transitioning from rigid static WAN failover to an automated, intelligent software-defined framework. By integrating **FortiGate SD-WAN** with an underlying MPLS-BGP and dual-ISP IPsec VPN infrastructure, this architecture delivers application-aware traffic steering, real-time link health monitoring, and deterministic bidirectional failover. 🛡️

The primary objective was to overcome the stateful failback limitations observed in traditional floating static routing architectures by deploying centralized SD-WAN orchestration.

---

## 🏗️ Network Architecture & Topology

### 🛠️ Core Infrastructure Components
* **🔥 FortiGate Next-Generation Firewalls (NGFW):** Configured as local SD-WAN controllers managing multi-path SLAs, traffic steering rules, and centralized interface member groups.
* **🏢 Customer Edge (CE) Routers:** On-premise routing nodes peering branch LANs with the service provider fabric.
* **🛰️ Provider Edge (PE) & Core (P) Routers:** Multi-protocol service provider cloud handling core label switching and multi-tenant isolation.
* **☁️ ISP Clouds:** Dual-provider public simulation loops acting as untrusted transit for secure overlays.

### 🛣️ Multi-Tier Routing Design
1. **🔄 Local Area Routing:** Multi-Area OSPF distributing internal branch segments into customer edge points.
2. **🤝 Service Provider Backbone:** Multiprotocol BGP (MP-BGP) running natively inside the MPLS core to dynamically exchange customer routes between PE nodes.
3. **🔒 Security Overlay:** Encrypted, crypto-mapped Site-to-Site IPsec VPN tunnels layered over public ISP interfaces to provide a secure alternative backup fabric.
4. **🧠 SD-WAN Layer:** Single virtual interface grouping physical and virtual connections (MPLS, ISP-1, ISP-2/VPN) under standardized policy rules.

---

## 🚦 Intelligent Traffic Steering & SLA Mechanics

### 🟢 1. Path SLA Monitoring (Health Check Performance)
* Continuous link evaluation via active **Link Health Monitors** tracking latency, jitter, and packet loss targets.
* Dynamically detects interface brownouts or total link failures across both underlay and overlay tunnels.

### 🔄 2. Automated, Stateful Failover and Failback
* **Failover:** Upon primary MPLS route disruption, the SD-WAN controller transparently transitions active sessions onto the encrypted IPsec VPN backup path.
* **Failback Resolution:** Unlike traditional configurations where stateful firewalls keep traffic trapped on a backup link to avoid socket breakage, the SD-WAN engine uses active SLAs to gracefully restore bidirectional traffic to the premium MPLS underlay the moment health metrics recover.

---

## ⚙️ Configuration Summary Reference

* **📊 Subnets Sample Configured:**
  * 🏢 HQ Internal Network Area: `172.16.1.0/24`
  * 🏬 Branch Internal Network Area: `172.16.3.0/24`
  * 🌐 Service Provider AS System: `65400`

* **✅ Verification & Validation:**
  * Performance verified using persistent end-to-end packet streams during manual link degradation, proving zero packet loss session preservation and automated traffic re-routing via FortiGate CLI diagnosis tools.

---
*👨‍💻 Developed by Engr. Sam Laurence Manapsal ECT, CCNA*
