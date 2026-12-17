# 📘 Networking Fundamentals: IPv4 & Traffic Modes
### Student-Ready Study Guide

| Field | Detail |
|---|---|
| **Domain** | Networking |
| **Session** | Networking Fundamentals — IPv4 & Traffic Modes |
| **Date** | 17 Dec 2026, 17:04 IST |
| **Prerequisites** | Basic computer literacy; no prior networking knowledge required |
| **Topics Covered** | IPv4 structure & address space, Public IP & ISPs, DHCP, Duplex modes, Unicast/Multicast/Broadcast |

---

## 1️⃣ Executive Session Summary & Learning Objectives

### Session Summary
This session explored **how devices get addresses and how data moves across a network**. We began with the anatomy of an **IPv4 address** — a 32-bit identifier yielding roughly **4.3 billion possible addresses** — and examined why a home user must obtain a **Public IP** from an **Internet Service Provider (ISP)** like Airtel or BSNL to reach the Internet. We then studied **DHCP**, the protocol that assigns IP addresses automatically, and closed with two "mode" families: **communication modes** (Simplex, Half-Duplex, Full-Duplex) and **traffic delivery modes** (Unicast, Multicast, Broadcast).

### Learning Objectives
By the end of this guide, you will be able to:

1. ✅ Explain the **32-bit structure** of an IPv4 address and calculate its total address space (2³² ≈ 4.3 billion).
2. ✅ Differentiate **Public vs. Private IP** addresses and describe the **ISP's role** in providing Internet connectivity.
3. ✅ Describe **DHCP** and walk through the **DORA** address-assignment process.
4. ✅ Distinguish **Simplex, Half-Duplex, and Full-Duplex** communication with real-world examples.
5. ✅ Distinguish **Unicast, Multicast, and Broadcast** traffic and identify use cases for each.
6. ✅ Verify IP configuration from the **command line** and troubleshoot common DHCP/addressing failures.

> ⚠️ **Trainer's Transcription Notes (Read First!)**
> - The word rendered as *"Unicorn"* in the raw transcript is **Unicast** — a speech-to-text error.
> - DHCP stands for **Dynamic Host *Configuration* Protocol** (the transcript's "Control" is a common classroom slip).
> - *"Destination Translation"* in the transcript refers to **data transmission** from Device A to Device B.

---

## 2️⃣ Improvised Deep-Dive Concept Notes

### 2.1 IPv4 — The 32-Bit Address System

**Definition — IPv4 (Internet Protocol version 4):** A globally recognized standard that gives every network interface a unique numeric label (an *IP address*) so devices can find and communicate with each other — exactly like a postal address lets letters find your house.

#### Structure of an IPv4 Address
An IPv4 address is **32 bits** long, divided into **4 sections called octets** (each 8 bits), written in **dotted-decimal notation**:

```
192 . 168 . 10 . 1
 8 bits | 8 bits | 8 bits | 8 bits   →  4 × 8 = 32 bits total
```

Each octet can range from **0 to 255** because 8 binary bits can represent 2⁸ = 256 values.

**Binary view of `192.168.10.1`:**
```
192      .  168      .  10       .  1
11000000 .  10101000 .  00001010 .  00000001
```

#### The "4.3 Billion" Math
The total number of unique IPv4 addresses:

$$2^{32} = 4,294,967,296 \approx 4.3 \text{ billion addresses}$$

💡 **Analogy — Phone Numbers:** Think of an IP address like a phone number. A phone number has limited digit slots, so only a fixed number of unique numbers exist. IPv4 has 32 "digit slots" (bits), capping us at ~4.3 billion numbers — which sounded enormous in the 1980s, but ran short once the whole planet went online. (This exhaustion is why **IPv6**, with 128 bits, exists.)

> 📌 **Note:** 4.3 billion is the *theoretical* maximum. Reserved ranges (private, multicast, loopback, etc.) reduce the number of usable public addresses.

---

### 2.2 Public IP Addresses & the ISP

**Definition — Public IP:** An IP address that is **globally unique** and **routable on the Internet**. No two devices on the Internet can share one at the same time.

**Definition — ISP (Internet Service Provider):** The company (Airtel, BSNL, Jio, ACT, etc.) that sells you Internet connectivity and assigns your connection a public IP address.

#### The Classroom Story (Formalized)
When you want Internet at home:

1. 🏠 Your home has **no Internet connection**.
2. 🚶 You approach an **ISP** and request a connection.
3. 📄 The ISP provisions your line and assigns your router a **public IP address** (typically dynamically, by default).
4. 🌍 Your home network can now send and receive traffic on the Internet.

**Definition — Private IP:** An address used **only inside a local network** (home/office LAN). These are *not* routable on the Internet and are **reused** in millions of networks worldwide.

| Feature | Public IP | Private IP |
|---|---|---|
| **Uniqueness** | Globally unique | Unique only within the local LAN |
| **Routable on Internet?** | ✅ Yes | ❌ No |
| **Who assigns it?** | ISP (ultimately from IANA/RIRs like APNIC) | Your router/DHCP server |
| **Private ranges (RFC 1918)** | — | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` |
| **Example** | `203.0.113.45` | `192.168.1.50` |

💡 **Analogy — Apartment Building:** Your **private IP** is like *Apartment 12B* — every building in the city has one, so it's only meaningful *inside* your building. Your **public IP** is the building's unique street address. The **router (running NAT)** is the receptionist who translates "Apartment 12B" into the building's street address when mail goes out, and routes incoming mail back to the right apartment.

---

### 2.3 Dynamic Addressing & DHCP

**Definition — DHCP (Dynamic Host Configuration Protocol):** An application-layer protocol that **automatically assigns** IP addresses and other network settings (subnet mask, default gateway, DNS servers) to devices, eliminating manual configuration.

> ✏️ **Correction from class:** DHCP = Dynamic Host **Configuration** Protocol (not "Control").

**Why DHCP matters:**
- 🖥️ Manually typing IPs into 500 office PCs is slow and error-prone.
- ⚔️ Manual assignment causes **IP conflicts** (two devices claiming the same address).
- ♻️ Addresses are **leased** and recycled efficiently when devices leave.

#### The DORA Process (How DHCP Assigns an Address)

| Step | Message | Direction | What Happens |
|---|---|---|---|
| 1 | **D**iscover | Client → Broadcast | "Is there a DHCP server out there?" |
| 2 | **O**ffer | Server → Client | "I can offer you `192.168.1.50`." |
| 3 | **R**equest | Client → Server | "I accept that address." |
| 4 | **A**cknowledge | Server → Client | "Confirmed — it's yours for a 24-hour lease." |

💡 **Analogy — Hotel Check-In:** The DHCP server is the **hotel front desk**. You arrive (Discover), the desk offers a vacant room (Offer), you accept (Request), they hand you the key and log it (Acknowledge). Your stay is a **lease** — if you stop renewing, the room (IP) is given to the next guest.

**Definition — Lease:** The time-limited "rental" of an IP address. The client must renew before expiry.

**Definition — APIPA (Automatic Private IP Addressing):** If DHCP *fails*, Windows self-assigns an address in `169.254.0.0/16`. Seeing a **169.254.x.x** address is a **red flag** meaning *"I could not reach a DHCP server."*

| Aspect | Static IP | Dynamic IP (DHCP) |
|---|---|---|
| Assignment | Manually configured | Automatically leased |
| Best for | Servers, printers, routers | Laptops, phones, general end-user devices |
| Conflict risk | Higher (human error) | Low (server-managed) |
| Admin overhead | High at scale | Low |

---

### 2.4 Communication Modes — Simplex, Half-Duplex, Full-Duplex

**Definition — Duplex:** Refers to the *direction(s)* in which data can flow between two devices (Device A ↔ Device B).

| Mode | Data Flow | Real-World Examples | Network Examples |
|---|---|---|---|
| **Simplex** | ➡️ One direction **only** | Radio broadcast, TV transmission, keyboard → computer | Cable TV feeds, sensor reporting |
| **Half-Duplex** | ↔️ Both directions, but **one at a time** | 📻 Walkie-talkie (military radios: *"Hello… over!"*), CB radio | Legacy Ethernet **hubs** (CSMA/CD) |
| **Full-Duplex** | ⇔ Both directions **simultaneously** | 📱 Mobile phone call — both people can talk and hear at once | Modern **switched** Ethernet, Wi-Fi links |

#### The Classroom Examples, Explained
- **Radio (Simplex):** The station transmits; your receiver only listens. You cannot talk back to the radio tower on that channel.
- **Walkie-talkie / Military radio (Half-Duplex):** Both soldiers have radios, but while one says *"Hello, hello!"* the other must wait and press *talk* to reply. If both press *talk* simultaneously, **nobody hears anything** — this is exactly what a **collision** is on a hub-based network.
- **Mobile phone (Full-Duplex):** Both callers speak and hear simultaneously — no "over-and-out" needed.

💡 **Analogy — Roads:**
- Simplex = **one-way street** 🚗➡️
- Half-duplex = **single-lane bridge** with a traffic light — traffic alternates direction 🚦
- Full-duplex = **two-lane road** — traffic flows both ways at the same time 🛣️

> 📌 **Why this matters:** Old Ethernet **hubs** forced half-duplex, causing **collisions** (devices talking over each other), handled by CSMA/CD. Modern **switches** create dedicated paths per port, enabling full-duplex and **eliminating collisions**.

---

### 2.5 Traffic Delivery Modes — Unicast, Multicast, Broadcast

**Definition — Traffic mode:** *How many* receivers a single transmission targets.

| Mode | Pattern | Analogy | Typical Use Cases |
|---|---|---|---|
| **Unicast** | One → **One** | 💌 A personal letter addressed to one person | Web browsing, email, file downloads — most Internet traffic |
| **Multicast** | One → **Selected group** | 🏫 A club newsletter sent only to subscribed members | IPTV, video conferencing, routing protocols (e.g., OSPF uses `224.0.0.5`) |
| **Broadcast** | One → **All** (in the local network) | 📢 A PA announcement heard by everyone in the hall | **ARP requests** ("Who has IP `192.168.1.1`?"), DHCP Discover |

#### Key Technical Details

- **Unicast:** One PC sends directly to another PC. The frame/packet is addressed to a *specific* destination IP and MAC. Efficient — only the intended device processes it.
- **Multicast:** Uses the reserved Class D range **`224.0.0.0 – 239.255.255.255`**. Only devices that have *joined the group* process the traffic. Saves bandwidth vs. sending the same stream as thousands of unicasts.
- **Broadcast:**
  - **Layer 2:** destination MAC `FF:FF:FF:FF:FF:FF` (all devices on the LAN must accept and inspect the frame).
  - **Layer 3:** `255.255.255.255` (limited broadcast) or the *last address of a subnet* (e.g., `192.168.1.255` in a `/24` network — the directed broadcast).
  - Broadcasts **do not cross routers** — they stay local.

💡 **Analogy — A Wedding Hall:**
- **Unicast** = whispering a message into one guest's ear.
- **Multicast** = announcing something only to the "bride's family" section.
- **Broadcast** = the emcee grabbing the mic and addressing **everyone** in the hall.

---

## 3️⃣ Hands-On Lab Scenarios & Troubleshooting Walkthroughs

### 🧪 Lab 1: Inspect Your IPv4 Configuration

**Windows:**
```powershell
ipconfig /all
```
**Key fields to identify in the output:**
```
IPv4 Address. . . . . . . . . . . : 192.168.1.50      ← your PRIVATE IP
Subnet Mask . . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . . : 192.168.1.1      ← your router
DHCP Enabled . . . . . . . . . . : Yes               ← dynamic addressing
DHCP Server . . . . . . . . . . . : 192.168.1.1
Lease Obtained . . . . . . . . . : 17-December-2026
Lease Expires . . . . . . . . . . : 18-December-2026
```

**Linux:**
```bash
ip addr show          # or: ip a
ip route show         # shows default gateway
```

✅ **Verification:** Confirm you have an IPv4 address, a gateway, and a DHCP server entry. Record your lease expiry time.

---

### 🧪 Lab 2: Identify Your Public vs. Private IP

**Step 1 — Find your *private* (LAN) address:**
```powershell
ipconfig
```

**Step 2 — Find your *public* (Internet-facing) address:**
```bash
curl ifconfig.me        # Linux/macOS/Git Bash
```
Or open a browser and search **"what is my IP"**.

**Step 3 — Compare.** Your private IP (e.g., `192.168.1.50`) differs from your public IP (e.g., `49.36.x.x`) — proof that your router is performing **NAT** between them.

✅ **Verification:** Private IP should fall inside RFC 1918 ranges (`10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`).

---

### 🧪 Lab 3: Watch DHCP Work — Release & Renew

**Windows:**
```powershell
ipconfig /release     # surrender your leased IP
ipconfig             # observe: IP now blank / 0.0.0.0
ipconfig /renew      # trigger a fresh DORA exchange
ipconfig             # confirm a new lease was granted
```

**Linux:**
```bash
sudo dhclient -r eth0     # release
sudo dhclient -v eth0     # verbose renew — watch DORA live!
```

**Bonus — Capture DORA in Wireshark:**
Filter: `udp.port == 67 || udp.port == 68`
You should see **Discover → Offer → Request → Acknowledge** in sequence.

✅ **Verification:** After `/renew`, `ipconfig` shows a valid IP and a fresh lease timestamp.

---

### 🧪 Lab 4: Configure Static IP + Build a Cisco DHCP Server

**Windows (static address):**
```powershell
netsh interface ipv4 set address name="Ethernet" static 192.168.1.50 255.255.255.0 192.168.1.1
netsh interface ipv4 set dnsservers name="Ethernet" static 8.8.8.8 primary
```

**Cisco IOS — DHCP server on a router:**
```cisco
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
R1(config)# ip dhcp pool LAN-POOL
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1
R1(dhcp-config)# dns-server 8.8.8.8
```

**Cisco IOS — client interface requesting DHCP:**
```cisco
R2(config)# interface GigabitEthernet0/1
R2(config-if)# ip address dhcp
R2(config-if)# no shutdown
```

**Verification:**
```cisco
R1# show ip dhcp binding        # see issued leases
R2# show ip interface brief     # confirm acquired address
```

---

### 🧪 Lab 5: Verify Duplex Settings

**Windows (PowerShell):**
```powershell
Get-NetAdapter | Select-Object Name, LinkSpeed, FullDuplex
```

**Linux:**
```bash
sudo ethtool eth0     # look for: Duplex: Full
```

**Cisco:**
```cisco
R1# show interfaces GigabitEthernet0/1
```
Look for the line: `Full-duplex, 1000Mb/s` — and note any `late collisions` counters (a symptom of half-duplex or duplex mismatch).

---

### 🧪 Lab 6: Observe Unicast vs. Broadcast on the Wire

**Step 1 — Ping a neighbor PC** (e.g., `192.168.1.60`):
```powershell
ping 192.168.1.60
```

**Step 2 — Inspect your ARP cache** (proof of the broadcast that happened first):
```powershell
arp -a
```
> Before your PC could send unicast pings, it had to **broadcast an ARP request** ("Who is `192.168.1.60`? Tell me your MAC!") to every device on the LAN.

**Step 3 — Wireshark filters:**
```
arp                              → see broadcast frames (dst: ff:ff:ff:ff:ff:ff)
icmp                             → see unicast ping packets
eth.addr == ff:ff:ff:ff:ff:ff    → ALL layer-2 broadcasts
igmp                             → multicast group membership traffic
```

✅ **Verification:** You should be able to point to one captured packet of each type: broadcast (ARP), unicast (ICMP echo), multicast (IGMP).

---

### 🔧 Troubleshooting Walkthroughs

#### Scenario A: "No Internet — `ipconfig` shows `169.254.10.22`"
**Diagnosis:** APIPA = **DHCP server was unreachable** when the client asked for an address.

| Step | Action | Command |
|---|---|---|
| 1 | Confirm the symptom | `ipconfig` → `169.254.x.x` |
| 2 | Check physical/Wi-Fi link | Cable seated? Correct SSID? |
| 3 | Force a fresh DORA | `ipconfig /release` then `ipconfig /renew` |
| 4 | If still failing, check the DHCP source | Is the router's DHCP service enabled? |
| 5 | Restart router/switch; retry | — |
| 6 | Workaround if server is truly down | Assign a valid static IP manually |

#### Scenario B: "Windows says another device is using my IP" (IP Conflict)
1. `ipconfig /release` → `ipconfig /renew` (request a different lease).
2. If static IPs are in play, find the squatter: check switch MAC tables / `arp -a`, or set the conflicting device to DHCP.
3. **Prevention:** configure DHCP servers with `ip dhcp excluded-address` to reserve static-only ranges.

#### Scenario C: "Local network works, but no Internet"
| Test | Result | Meaning |
|---|---|---|
| `ping 192.168.1.1` (gateway) | ❌ Fails | Local LAN / cabling / VLAN issue |
| `ping 8.8.8.8` | ❌ Fails | Gateway, router NAT, or ISP problem |
| `ping 8.8.8.8` ✅ but `ping google.com` ❌ | Mixed | **DNS failure** — set DNS to `8.8.8.8` and retest |

#### Scenario D: "Link is up but painfully slow; errors on the port"
**Diagnosis:** Duplex mismatch (one end forced full, other half).
**Fix:** Set **both ends to autonegotiate**, or manually match duplex on both sides. Verify with `show interfaces` (watch collision/late-collision counters).

---

## 4️⃣ Top 12 Technical Interview Questions & Model Answers

**Q1. What is an IPv4 address, and why do we say it is 32-bit?**
> IPv4 is the addressing system of the Internet. Each address is 32 binary bits long, split into four 8-bit octets written in dotted-decimal (e.g., `192.168.10.1`). Since each octet holds 8 bits, it ranges 0–255. "32-bit" refers to the total length of the address, which directly determines the address space.

**Q2. How many total IPv4 addresses exist, and why did we eventually need IPv6?**
> 2³² = 4,294,967,296 ≈ 4.3 billion. This seemed sufficient originally, but the explosion of PCs, phones, and IoT devices exhausted the pool (further reduced by reserved ranges). IPv6, with 128 bits (~340 undecillion addresses), was created to solve this scarcity.

**Q3. What is the difference between a public and a private IP address?**
> A **public IP** is globally unique and routable on the Internet — it's assigned by your ISP. A **private IP** is only valid inside a local network and comes from RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). A router performing **NAT** translates between the two, allowing many private devices to share one public address.

**Q4. What is an ISP, and what happens when a home user requests an Internet connection?**
> An ISP (Airtel, BSNL, Jio, etc.) sells Internet access and manages public IP allocation. When you subscribe, the ISP provisions your line and assigns your router a public IP — usually dynamically by default. Without this public address, your home network has no globally reachable identity on the Internet.

**Q5. What is DHCP and why is it preferred over manual configuration?**
> DHCP (Dynamic Host Configuration Protocol) automatically assigns IP addresses, subnet masks, gateways, and DNS servers. It scales to hundreds of devices, prevents human-error IP conflicts, and recycles addresses through time-limited **leases** when devices leave the network.

**Q6. Explain the DORA process.**
> **Discover:** the client broadcasts, searching for a DHCP server. **Offer:** the server proposes an available address. **Request:** the client formally accepts the offered address. **Acknowledge:** the server confirms and records the lease. The client then applies the address and can communicate. (Runs over UDP, ports 67 server / 68 client.)

**Q7. A user's machine shows IP `169.254.19.3`. What does this tell you?**
> That is an **APIPA** (link-local) address, meaning the client's DHCP requests went unanswered — the DHCP server was unreachable. I'd check the physical/Wi-Fi link, run `ipconfig /release` + `/renew`, verify the router's DHCP service is enabled, and check whether the DHCP scope is exhausted. If the server is genuinely down, I'd assign a valid static IP as a temporary workaround.

**Q8. When would you choose a static IP instead of DHCP?**
> For devices other devices must *reliably find*: servers, network printers, routers, switches, cameras. DHCP is ideal for end-user devices that come and go. Best practice: keep static devices in a range **excluded from the DHCP pool** to avoid conflicts.

**Q9. Differentiate simplex, half-duplex, and full-duplex with examples.**
> **Simplex** — data flows one way only (radio/TV broadcast, keyboard → PC). **Half-duplex** — both directions but alternately, one at a time (walkie-talkie, legacy hub-based Ethernet — prone to collisions). **Full-duplex** — simultaneous bidirectional flow (phone call, modern switched Ethernet — no collisions).

**Q10. Why did hub-based Ethernet suffer collisions, and how do switches solve it?**
> A hub repeats every bit out all ports, so the whole segment shares one collision domain and must run half-duplex with CSMA/CD — two simultaneous senders collide. A switch builds a MAC address table and forwards frames only to the destination port, giving each port its own collision domain and enabling full-duplex, which eliminates collisions entirely.

**Q11. Differentiate unicast, multicast, and broadcast traffic.**
> **Unicast** is one-to-one — the bulk of traffic (web, email). **Multicast** is one-to-a-subscribed-group using the `224.0.0.0–239.255.255.255` range (IPTV, OSPF's `224.0.0.5`). **Broadcast** is one-to-all devices on the local network — e.g., ARP requests using MAC `FF:FF:FF:FF:FF:FF` or IP `255.255.255.255`. Broadcasts are efficient for discovery but are blocked by routers, keeping them local.

**Q12. (Scenario) A user reports "no Internet." `ipconfig` shows `169.254.10.22`. Walk me through your troubleshooting.**
> First, I recognize APIPA — DHCP failed. Step 1: verify link state (cable/Wi-Fi). Step 2: `ipconfig /release` and `/renew` to force a new DORA exchange. Step 3: if it fails, check the DHCP server/router — is DHCP enabled, is the scope exhausted (`show ip dhcp binding` on Cisco)? Step 4: test connectivity layer-by-layer — ping gateway, then `ping 8.8.8.8`, then a domain name (to isolate DNS). Step 5: if the DHCP server is down, assign a valid static IP as a stopgap and escalate the server issue. This isolates the fault systematically: physical → addressing → gateway → DNS.

---

## 5️⃣ Quick Revision Cheat Sheet

### 🔢 Key Numbers at a Glance
| Fact | Value |
|---|---|
| IPv4 total length | **32 bits** = 4 octets × 8 bits |
| Octet range | 0–255 |
| Total IPv4 addresses | 2³² = **4,294,967,296 ≈ 4.3 billion** |
| DHCP ports | UDP **67** (server), **68** (client) |
| APIPA range | `169.254.0.0/16` ← **"DHCP failed" red flag** |
| Multicast range | `224.0.0.0 – 239.255.255.255` |
| Broadcast MAC | `FF:FF:FF:FF:FF:FF` |
| Broadcast IP (limited) | `255.255.255.255` |
| Loopback | `127.0.0.1` |

### 🏠 Private Ranges (RFC 1918)
| Range | CIDR | Mnemonic |
|---|---|---|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` | **10** = big enterprises |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` | **172** = medium |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` | **192.168** = home labs |

### 📡 Duplex Modes — 10-Second Recall
| Mode | Flow | Think of… |
|---|---|---|
| Simplex | ➡️ One-way | **Radio broadcast** |
| Half-Duplex | ↔️ Alternate | **Walkie-talkie** ("Hello… over!") |
| Full-Duplex | ⇔ Simultaneous | **Phone call** |

### 📬 Traffic Modes — 10-Second Recall
| Mode | Pattern | Think of… |
|---|---|---|
| Unicast | 1 → 1 | **Personal letter** |
| Multicast | 1 → subscribed group | **Club newsletter** |
| Broadcast | 1 → everyone (local) | **PA announcement** |

### 🧠 Mnemonics
- **DORA** = **D**iscover → **O**ffer → **R**equest → **A**cknowledge (*"Dora the Explorer goes hunting for an IP"*)
- **Uni** = one · **Multi** = many · **Broad** = all
- **169.254** = *"1-6-9, your DHCP went to die."*

### ⌨️ Command Quick Reference
| Task | Windows | Linux | Cisco IOS |
|---|---|---|---|
| View IP config | `ipconfig /all` | `ip a` | `show ip int brief` |
| Release / renew DHCP | `ipconfig /release` → `/renew` | `dhclient -r` → `dhclient -v` | `ip address dhcp` (client) |
| Test connectivity | `ping`, `tracert` | `ping`, `traceroute` | `ping` |
| View ARP cache | `arp -a` | `ip neigh` | `show ip arp` |
| Check duplex | `Get-NetAdapter` | `ethtool eth0` | `show interfaces` |
| DHCP leases (server) | — | — | `show ip dhcp binding` |

### 🚩 Red Flags & Instant Diagnoses
| Symptom | Instant Diagnosis |
|---|---|
| IP = `169.254.x.x` | DHCP unreachable → check link, renew, check server |
| "IP conflict" message | Duplicate address → renew or move statics outside DHCP pool |
| Ping IP ✅, ping domain ❌ | DNS failure → set DNS `8.8.8.8` |
| Ping gateway ❌ | Local LAN/cabling/VLAN issue |
| Collisions / late collisions on a port | Half-duplex or duplex mismatch → autonegotiate both ends |

---

> 🎯 **Exam-Ready One-Liner:** *An IPv4 address is a 32-bit (≈4.3-billion-space) identifier; your ISP provides the public one, DHCP leases the private one automatically, data flows in simplex/half/full duplex, and travels as unicast, multicast, or broadcast traffic.*