# NetBridge

<img width="1839" height="804" alt="Screenshot 2026-04-09 123535" src="https://github.com/user-attachments/assets/871f7bab-3766-4dc2-876c-5f26e2e6addd" />

---

# 🌐 NetBridge — Enterprise Network Simulation

## 📌 Overview

**NetBridge** is a full-scale enterprise network simulation built using Cisco Packet Tracer.
The project demonstrates how to design, configure, and connect two geographically separated networks using real-world routing protocols and enterprise-level services.

This simulation reflects a realistic scenario of interconnecting two autonomous systems with high availability, scalability, and centralized services.

---

## 🏗️ Network Architecture

The network consists of two independent sites:

* **AS100** (Site A)
* **AS200** (Site B)

Both sites are connected via a **WAN Serial Link** using **External BGP (eBGP)** for inter-domain routing, while **OSPF Area 0** is used internally within each site.

---

## 🔧 Key Features

* ✅ Two Autonomous Systems (**AS100 & AS200**) connected via **eBGP**
* ✅ **OSPF (Area 0)** for dynamic internal routing
* ✅ **DHCP** configured on routers for automatic IP assignment
* ✅ Centralized **Web Server & DNS Server**
* ✅ Full connectivity between both sites
* ✅ Structured IP addressing using **/30 point-to-point links**
* ✅ Scalable and modular network design

---

## 📡 Technologies Used

* **BGP (eBGP)** — Interconnecting different autonomous systems
* **OSPF (Area 0)** — Internal routing within each site
* **DHCP** — Automatic IP address distribution
* **DNS & HTTP** — Centralized network services
* **Cisco IOS CLI** — Full manual configuration

---

## 🖥️ Devices Used

* 6 × Cisco 2911 Router
* Multiple Cisco Catalyst 2960 Switch
* End devices (PCs & Laptops)
* Servers (Web & DNS)


---

## 🔗 Routing Design

* **eBGP** used between AS100 and AS200 for inter-site communication
* **OSPF Area 0** ensures fast and dynamic routing inside each site
* Proper route advertisement between BGP and OSPF domains

---

## 🧠 What This Project Demonstrates

* Real-world enterprise network design principles
* Integration between different routing protocols (**BGP + OSPF**)
* WAN connectivity and inter-AS communication
* Network scalability and modular architecture
* Hands-on experience with Cisco CLI configuration

---

## 🚀 How to Run the Project

1. Open the project file using Cisco Packet Tracer
2. Start the simulation mode
3. Test connectivity:


4. Explore routing tables:

   * `show ip route`
   * `show ip bgp`
   * `show ip ospf neighbor`

---

## 📸 Screenshots

*(Add your topology screenshots here)*

---

## 📬 Author

**Belal Eladawy**
Network Engineer

---

