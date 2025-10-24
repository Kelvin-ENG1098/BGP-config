# BGP Configuration Topology

This repository contains a **Border Gateway Protocol (BGP)** lab topology configured across three routers — **R1**, **R2**, and **R3** — to demonstrate **external BGP (eBGP)** peering, **route advertisement**, and **connectivity** between different autonomous systems.

---

## 🧩 Topology Summary

| Router | Role | Autonomous System (AS) | Interfaces | Notes |
|---------|------|------------------------|-------------|-------|
| **R1** | Edge Router 1 | AS 65001 | GE0/0–GE0/3, Serial0/0–0/3 | Connects to R2 |
| **R2** | Core Router | AS 65002 | GE0/0–GE0/3, Serial0/0–0/3 | Peers with R1 and R3 |
| **R3** | Edge Router 2 | AS 65003 | GE0/0–GE0/3, Serial0/0–0/3 | Connects to R2 |

---

## ⚙️ Files Included

- **BGP.topo** — Network topology definition (compatible with EVE-NG and GNS3)  
- *(Optional)* **R1.cfg**, **R2.cfg**, **R3.cfg** — Router configuration files  
- **README.md** — Documentation file (this one)

---

## 🧱 Lab Description

This lab simulates three autonomous systems (AS) connected in a linear topology, each representing an independent routing domain that communicates using **eBGP**:

```
[R1:AS65001] --- [R2:AS65002] --- [R3:AS65003]
```

Each router forms an **eBGP neighbor relationship** with its directly connected peer:
- R1 ↔ R2  
- R2 ↔ R3  

The routers exchange route advertisements, enabling full inter-AS connectivity and demonstrating BGP route propagation.

---

## 🚀 How to Run the Lab

### 🧪 On EVE-NG

1. Upload the `BGP.topo` file to your EVE-NG lab directory:
   ```bash
   /opt/unetlab/labs/BGP.topo
   ```
2. Open the topology in EVE-NG.
3. Start all routers.
4. Access each router console and verify BGP sessions:
   ```bash
   show ip bgp summary
   ```
5. Check learned routes:
   ```bash
   show ip bgp
   ```

---

### ⚡ On GNS3

1. Import the `BGP.topo` file into your GNS3 workspace.
2. Assign router images (Cisco IOSv or CSR1000v recommended).
3. Start all devices and configure BGP settings.
4. Test route advertisements and neighbor connectivity.

---

## 🔍 Verification Commands

Use these commands to confirm connectivity and routing:

```bash
show ip bgp summary
show ip route
show ip protocols
ping <neighbor IP>
```

---

## 🎯 Learning Objectives

- Configure and verify **eBGP** between multiple ASNs.  
- Practice route advertisement, prefix learning, and path selection.  
- Understand **AS path**, **next-hop**, **local preference**, and **weight** attributes.  
- Analyze BGP neighbor relationships and convergence behavior.  

---

## 🧰 Requirements

- **EVE-NG** or **GNS3** platform  
- **Cisco IOSv** or **CSR1000v** images (or any BGP-capable OS)  
- Basic understanding of **IP addressing**, **routing**, and **BGP fundamentals**

---

## 🧠 Tips for Extension

- Add **route filtering** using prefix lists or route-maps.  
- Experiment with **AS path prepending** and **local preference**.  
- Introduce additional routers or internal BGP (iBGP) links.  
- Capture packets on interfaces to analyze **BGP OPEN**, **UPDATE**, and **KEEPALIVE** messages.

---

## 👤 Author

**Kelvin Nderitu Maina**  
Network Engineer | Cybersecurity Analyst | Web Developer  
📧 kmainanderitu44@gmail.com  
🌐 [GitHub](https://github.com/yourusername)

---

> 🧩 *This topology provides a practical environment for mastering BGP fundamentals, route propagation, and inter-AS connectivity in a virtual lab setup.*
