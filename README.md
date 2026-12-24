# RIP Dynamic Routing Lab - Cisco Packet Tracer

## 📌 About This Project
This is my Dynamic Routing lab using RIP (Routing Information Protocol) in Cisco Packet Tracer. I am still learning networking, and this lab helped me understand how routers learn routes automatically.

After completing Static Routing, this was my next step to learn Dynamic Routing.

## 🛠️ Lab Setup
- **Tool:** Cisco Packet Tracer
- **Routers:** 9 x Cisco 2911 Routers
- **Networks:** 10 Networks
- **IP Range:** 192.168.1.0/24 to 192.168.10.0/24
- **Protocol:** RIP Version 2

## ⚙️ Configuration Commands
I used these commands on every router:

enable
configure terminal
router rip
version 2
network 192.168.1.0
network 192.168.2.0
no auto-summary
end

> Note: Network address changes on each router according to its directly connected networks.

## ✅ Verification
I verified the lab using:
- `show ip route` - Routes learned by RIP are shown with **R**
- `show ip protocols`
- `ping` - All pings were Successful

## 💡 What I Learned
1. In Static Routing, I had to write every route manually.
2. In RIP, routers automatically share their routing table with neighbors.
3. RIP chooses the path with the lowest hop count.
4. RIP can work for maximum 15 hops.

## 📸 Screenshots
Screenshots of the topology and successful pings are available in the `screenshots` folder.

## 🚀 Next Step
Next, I will learn EIGRP and OSPF.

---
*Learning in Public | Networking Student*
