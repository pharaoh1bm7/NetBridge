# NetBridge

<img width="1839" height="804" alt="Screenshot 2026-04-09 123535" src="https://github.com/user-attachments/assets/871f7bab-3766-4dc2-876c-5f26e2e6addd" />

Copy

🌐 NetBridge
Enterprise Network Design with BGP & OSPF
by Belal Eladawy

📌 Project Overview
NetBridge is a full enterprise network simulation built in Cisco Packet Tracer, connecting two geographically separated sites using BGP (eBGP) across a WAN serial link, with OSPF running internally at each site. All end devices receive IP addresses automatically via DHCP, and centralized servers (Web + DNS) are hosted at the core.

🗺️ Network Topology
┌─────────────────────────────┐        eBGP (Serial)        ┌─────────────────────────────┐
│         AS 100 — Site A     │ ══════════════════════════  │         AS 200 — Site B     │
│                             │    10.0.0.0/30              │                             │
│  Router4 ── Router8 ──────────────────────────────── Router9 ── Router6                 │
│  Router5 ──/   (BGP GW)     │                             │   (BGP GW) \── Router7      │
│                             │                             │                             │
│  PCs: 192.168.1.x           │                             │  Laptops: 192.168.3.x       │
│       192.168.2.x           │                             │           192.168.4.x       │
└─────────────────────────────┘                             └─────────────────────────────┘
                                                                     │
                                                            Web Server: 192.168.100.2
                                                            DNS Server: 192.168.100.3
🔧 Technologies Used
Technology	Role
Cisco 2911 Router	Core routing at all sites
Cisco 2960 Switch	LAN switching for end devices
OSPF (Area 0)	Internal routing within each AS
eBGP	Inter-site routing between AS100 and AS200
DHCP	Automatic IP assignment for PCs and Laptops
DNS Server	Domain name resolution (www.netbridge.com)
Web Server	HTTP server accessible from both sites

📋 IP Addressing Table
WAN & Inter-Router Links
Link	Network	Router A	Router B
Router4 ↔ Router8	172.16.1.0/30	Gig0/0 → 172.16.1.1	Gig0/1 → 172.16.1.2
Router5 ↔ Router8	172.16.2.0/30	Gig0/0 → 172.16.2.1	Gig0/0 → 172.16.2.2
Router6 ↔ Router9	172.16.3.0/30	Gig0/0 → 172.16.3.2	Gig0/1 → 172.16.3.1
Router7 ↔ Router9	172.16.4.0/30	Gig0/0 → 172.16.4.2	Gig0/0 → 172.16.4.1
BGP Serial Link	10.0.0.0/30	Router8 Se0/0/0 → 10.0.0.1	Router9 Se0/0/0 → 10.0.0.2

LAN Networks
Router	Interface	Network	DHCP Pool
Router4	Gig0/1	192.168.1.0/24	192.168.1.10 – 192.168.1.254
Router5	Gig0/1	192.168.2.0/24	192.168.2.10 – 192.168.2.254
Router6	Gig0/1	192.168.3.0/24	192.168.3.10 – 192.168.3.254
Router7	Gig0/1	192.168.4.0/24	192.168.4.10 – 192.168.4.254

Server Network (Router9 — Gig0/2)
Device	IP	Role
Router9 Gig0/2	192.168.100.1	Gateway
Web Server	192.168.100.2 (Static)	HTTP — www.netbridge.com
DNS Server	192.168.100.3 (Static)	DNS Resolution
