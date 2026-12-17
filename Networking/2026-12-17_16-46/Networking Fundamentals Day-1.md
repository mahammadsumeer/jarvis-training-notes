# Networking Fundamentals Day-1: Comprehensive Study Guide

> **Session Metadata**  
> **Domain:** Networking | **Title:** Networking Fundamentals Day-1 | **Date:** 2026-12-17 16:42 IST  
> **Target Audience:** Entry-level Network Engineers, Help Desk Techs, SysAdmin Trainees  
> **Prerequisites:** Basic computer literacy, familiarity with OS navigation (Windows/Linux)

---

## 1. Executive Session Summary & Learning Objectives

### 🎯 Session Overview
This foundational session establishes the physical and logical building blocks of modern networking. We progress from **hardware health verification** (Layer 1 troubleshooting) → **switch port operational modes** (Layer 2 trunk negotiation) → **device file system navigation** (Cisco IOS architecture). The day bridges physical infrastructure reality with logical configuration logic.

### 📋 Learning Objectives (Bloom’s Taxonomy Aligned)
| Level | Objective | Assessment Method |
|-------|-----------|-------------------|
| **Remember** | Identify POST failure symptoms: no power, no POST, no display | Oral quiz / Lab observation |
| **Understand** | Explain the DTP negotiation states: `dynamic desirable` vs `dynamic auto` | Diagram the negotiation flowchart |
| **Apply** | Navigate Cisco IOS `flash:`/`nvram:` filesystems to locate `startup-config` & IOS images | Guided CLI lab + verification steps |
| **Analyze** | Correlate physical LED patterns (SYST, PWR, PORT) to Layer 1/2 fault domains | Troubleshooting scenario worksheet |
| **Evaluate** | Choose correct trunk negotiation mode for a given design requirement (security vs automation) | Design justification write-up |

### 🏷️ Key Terms Glossary
| Term | Definition | Layer |
|------|------------|-------|
| **POST** | Power-On Self-Test: firmware diagnostics run before OS load | 1 (Physical) |
| **DTP** | Dynamic Trunking Protocol: Cisco proprietary trunk negotiation | 2 (Data Link) |
| **Dynamic Desirable** | Actively *attempts* to trunk; becomes trunk if neighbor is `desirable`, `auto`, or `trunk` | 2 |
| **Dynamic Auto** | Passively *waits* for neighbor to request trunk; default on many platforms | 2 |
| **Flash Memory** | Non-volatile storage for IOS images, backups, logs | Mgmt Plane |
| **NVRAM** | Non-Volatile RAM holding `startup-config` | Mgmt Plane |

---

## 2. Improvised Deep-Dive Concept Notes

### 2.1 Hardware Boot Sequence & Layer-1 Troubleshooting
> **Transcript Anchor:** *“system not booting system no power no poster no display / related trouble shooting”*

#### The Boot Flow (Cisco Catalyst Switch Example)
```mermaid
graph TD
    A[AC Power Applied] --> B{PSU OK?}
    B -- No --> C[No Fans / No LEDs]
    B -- Yes --> D[POST Begins]
    D --> E{POST Pass?}
    E -- No --> F[Amber SYST LED / Error Codes]
    E -- Yes --> G[Bootloader Loads]
    G --> H[IOS Decompresses from Flash]
    H --> I[IOS Initializes Interfaces]
    I --> J[Running Config Loaded]
```

#### Systematic "No Power / No POST / No Display" Troubleshooting Matrix

| Symptom | Probable Cause | Verification Step | Resolution |
|---------|----------------|-------------------|------------|
| **Zero LEDs, silent fans** | Failed PSU, unplugged power cord, tripped breaker | 1. Check outlet with lamp<br>2. Reseat power cable<br>3. Test PSU with multimeter (12V/5V rails) | Replace PSU / Power cord |
| **Amber SYST LED solid** | POST failure (RAM, CPU, ASIC) | 1. Console into switch (9600-8-N-1)<br>2. Observe ROMMON output | Reseat modules / RMA chassis |
| **Green SYST blinking, no console output** | Corrupt IOS / Config register 0x2142 | 1. Break sequence (Ctrl+Break)<br>2. `confreg 0x2102`<br>3. `boot flash:packages.conf` | Reload IOS via TFTP / USB |
| **Port LEDs never illuminate** | Bad patch cable, disabled port, speed/duplex mismatch | 1. `show interface status`<br>2. Swap known-good cable<br>3. `no shutdown` | Replace cable / Enable port |

> **Pro Tip:** Always carry a **USB-C to RJ45 console cable** and a **known-good Cat6 patch cord** in your go-bag. 80% of "network down" tickets are Layer 1.

---

### 2.2 Switch Port Operational Modes & DTP Deep Dive
> **Transcript Anchor:** *“dynamic desirable meaning / switch folder”*

#### DTP Negotiation State Machine
```mermaid
stateDiagram-v2
    [*] --> Down
    Down --> Negotiating : Link Up
    Negotiating --> Trunk : Neighbor = Desirable/Trunk
    Negotiating --> Access : Neighbor = Auto/Access
    Trunk --> Down : Link Down
    Access --> Down : Link Down
```

#### Mode Comparison Table
| Configured Mode | DTP Frames Sent? | Becomes Trunk If Neighbor Is... | Becomes Access If Neighbor Is... | Use Case |
|-----------------|------------------|----------------------------------|-----------------------------------|----------|
| **`switchport mode trunk`** | Yes (Desirable) | Any except `access` | Never | Server uplinks, router-on-stick |
| **`switchport mode access`** | **No** | Never | Always | End hosts, printers, APs (static) |
| **`dynamic desirable`** | **Yes** | `trunk`, `desirable`, `auto` | `access` | **Legacy auto-trunking** (discouraged) |
| **`dynamic auto`** (Default) | **No** | `trunk`, `desirable` | `access`, `auto` | Passive negotiation |
| **`nonegotiate`** + `trunk` | **No** | N/A (Forced) | N/A | **Security best practice** |

#### Security Implication: VLAN Hopping via DTP
```text
Attacker (Dynamic Desirable)  <--DTP-->  Victim Switch (Dynamic Auto)
Result: Attacker becomes TRUNK → Receives ALL VLAN traffic
Mitigation:
  1. `switchport mode access` on all access ports
  2. `switchport nonegotiate` on all trunk ports
  3. `spanning-tree portfast bpduguard enable` on access ports
```

> **Analogy:** DTP is like two people deciding who opens a door.  
> - **Trunk** = "I'll open it, come on in."  
> - **Desirable** = "I'll open it *if* you're willing."  
> - **Auto** = "I'll wait for *you* to open it."  
> - **Access** = "Door stays shut for everyone."  
> - **Nonegotiate** = "Door is bolted open/closed—no discussion."

---

### 2.3 Cisco IOS File System Architecture ("Switch Folder")
> **Transcript Anchor:** *“switch folder”*

#### Directory Tree Visualization
```text
switch# dir /
Directory of /

  drwx  4096  Dec 17 2026 16:00  flash:        <-- Primary storage (IOS, backups)
  drwx  1024  Dec 17 2026 15:58  nvram:        <-- startup-config, private-config
  drwx   512  Dec 17 2026 16:00  system:       <-- Running config, memory, logging
  drwx   512  Dec 17 2026 16:00  tmpsys:       <-- Temporary files (crashinfo)
  drwx  2048  Dec 17 2026 15:55  usbflash0:    <-- External USB (if inserted)
  drwx   512  Dec 17 2026 16:00  webui:        <-- Embedded GUI files
```

#### Critical Files & Their Purpose
| Filesystem | Key File | Purpose | Backup Command |
|------------|----------|---------|----------------|
| **flash:** | `cat9k_iosxe.17.09.01.SPA.bin` | IOS-XE Software Image | `copy flash: tftp://10.1.1.10/` |
| **flash:** | `vlan.dat` | VLAN Database (VTP) | `copy flash:vlan.dat tftp://...` |
| **nvram:** | `startup-config` | Persistent Configuration | `copy startup-config tftp://...` |
| **system:** | `running-config` | Active Configuration | `copy running-config startup-config` |
| **tmpsys:** | `crashinfo_*` | Post-crash Diagnostics | `copy tmpsys:crashinfo_* tftp://...` |

#### File Operation Cheatsheet
```bash
# View IOS version & boot variable
show version | include System image|Configuration register

# Backup running config to TFTP
copy running-config tftp://192.168.1.50/bkp/sw1-run-$(date +%F).cfg

# Backup startup config to USB
copy startup-config usbflash0:configs/sw1-startup-$(date +%F).cfg

# Secure erase before decommission
erase /all nvram:
erase flash:  # Confirm twice!
```

---

## 3. Hands-On Lab Scenarios & Troubleshooting Walkthroughs

### Lab Topology
```text
[PC-A]---(Gi1/0/1) [SW-ACCESS] (Gi1/0/24)---[SW-CORE]---(Gi0/0) [RTR-GW]
       VLAN 10          VLAN 10,20,99         VLAN 99 (Mgmt)
```

### Lab 1: Layer-1 Triage – "Dead Switch" Simulation
**Scenario:** SW-ACCESS shows **no LEDs, no fan noise**. Console session stays blank.

#### Step-by-Step Resolution
```bash
# 1. Physical verification (NO CLI YET)
#    [ ] Power cable seated both ends?
#    [ ] Outlet live? (Test with phone charger)
#    [ ] PSU switch ON? (Some models have rear toggle)

# 2. If dual PSU: Reseat PSU-2, check `show environment power`
SW-ACCESS# show environment power
Power Supply  Model No         Type       Status       Sensor
------------- ---------------- ---------- ------------ ------
PSU-1         PWR-C1-715WAC    AC 715W    OK           Good
PSU-2         PWR-C1-715WAC    AC 715W    **Failed**   **Bad**

# 3. Hot-swap PSU-2 (if supported) or schedule RMA
# 4. Verify POST passes after replacement
SW-ACCESS# show logging | include POST
*Dec 17 16:45: POST: All tests passed.
```

> **Verification Checklist:**  
> ☐ SYST LED solid green  
> ☐ Console prompt appears  
> ☐ `show version` shows correct uptime  
> ☐ All interfaces `up/up` (or `down/down` if unplugged)

---

### Lab 2: DTP Negotiation Lab – Secure the Trunk
**Goal:** Configure SW-ACCESS ↔ SW-CORE link as **static trunk with DTP disabled**.

#### Initial State (Default)
```bash
SW-ACCESS# show interfaces Gi1/0/24 switchport
Name: Gi1/0/24
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Negotiation of Trunking: On
```

#### Configuration Steps
```bash
# On BOTH switches (SW-ACCESS & SW-CORE)
conf t
interface Gi1/0/24
  switchport trunk encapsulation dot1q   # Only if platform supports ISL (legacy)
  switchport mode trunk
  switchport nonegotiate                 # CRITICAL: Disables DTP
  switchport trunk allowed vlan 10,20,99
  spanning-tree portfast trunk           # Optional: faster convergence
end

# Verification
SW-ACCESS# show interfaces Gi1/0/24 trunk
Port        Mode             Encapsulation  Status        Native vlan
Gi1/0/24    on               802.1q         trunking      99

Port        Vlans allowed on trunk
Gi1/0/24    10,20,99

Port        Vlans allowed and active in management domain
Gi1/0/24    10,20,99

SW-ACCESS# show dtp interface Gi1/0/24
DTP information for GigabitEthernet1/0/24:
  TOS/TAS/TNS: TRUNK/ON/ON
  TOT/TAT/TNT: 802.1Q/802.1Q/802.1Q
  Neighbor address 1: 0011.2233.4455
  Neighbor address 2: 0000.0000.0000
  Hello timer expiration (sec): 0
  **Negotiation: DISABLED**  <-- CONFIRMED
```

#### Troubleshooting: "Trunk Won't Form"
```bash
# Symptom: Port stays 'down/down' or 'access'
# Checklist:
1. Speed/Duplex mismatch?
   SW# show interfaces Gi1/0/24 status
   # Fix: speed 1000 / duplex full (or auto/auto on both ends)

2. Native VLAN mismatch?
   SW# show interfaces trunk | include Native
   # Fix: switchport trunk native vlan 99 (match both sides)

3. VLAN not created locally?
   SW# show vlan brief | include 20
   # Fix: vlan 20 / name SERVERS

4. DTP frame filtering by upstream device?
   # Fix: Ensure `nonegotiate` on BOTH ends or hard-code `mode trunk`
```

---

### Lab 3: IOS File System Navigation & Backup Routine
**Objective:** Perform full config + IOS backup to TFTP server (192.168.1.50).

#### Step-by-Step Execution
```bash
# 1. Verify TFTP reachability
SW-ACCESS# ping 192.168.1.50 repeat 3
!!!
Success rate is 100 percent

# 2. Check flash space & IOS filename
SW-ACCESS# dir flash: | include .bin
  12345678  Dec 17 2026 16:00  cat9k_iosxe.17.09.01.SPA.bin

# 3. Backup IOS Image
SW-ACCESS# copy flash:cat9k_iosxe.17.09.01.SPA.bin tftp://192.168.1.50/ios/
Address or name of remote host [192.168.1.50]?
Destination filename [cat9k_iosxe.17.09.01.SPA.bin]?
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
[OK - 452,312,448 bytes copied in 12.4 secs (36,476,810 bytes/sec)]

# 4. Backup Startup Config
SW-ACCESS# copy startup-config tftp://192.168.1.50/configs/SW-ACCESS-startup-20261217.cfg
Destination filename [SW-ACCESS-startup-20261217.cfg]?
!!
[OK - 2,847 bytes copied]

# 5. Backup Running Config (Best Practice: Daily)
SW-ACCESS# copy running-config tftp://192.168.1.50/configs/SW-ACCESS-running-20261217.cfg
!!

# 6. Verify files on TFTP server (from Linux jump host)
$ ls -lh /tftpboot/
-rw-r--r-- 1 tftp tftp  432M Dec 17 16:45 cat9k_iosxe.17.09.01.SPA.bin
-rw-r--r-- 1 tftp tftp  2.8K Dec 17 16:46 SW-ACCESS-startup-20261217.cfg
-rw-r--r-- 1 tftp tftp  3.1K Dec 17 16:46 SW-ACCESS-running-20261217.cfg
```

#### Disaster Recovery Drill: "Corrupt Startup Config"
```bash
# Simulate: Accidental `erase startup-config` + reload
SW-ACCESS# erase startup-config
Erasing the nvram filesystem will remove all configuration files! Continue? [confirm] y
SW-ACCESS# reload
# ... Switch boots to initial configuration dialog (System Configuration Dialog) ...

# RECOVERY PROCEDURE (from ROMMON or fresh boot):
# 1. Say 'no' to initial dialog
# 2. Enter privileged exec
SW-ACCESS> en
SW-ACCESS# copy tftp://192.168.1.50/configs/SW-ACCESS-startup-20261217.cfg startup-config
Destination filename [startup-config]?
Accessing tftp://192.168.1.50/configs/SW-ACCESS-startup-20261217.cfg...
Loading SW-ACCESS-startup-20261217.cfg from 192.168.1.50 (via GigabitEthernet0/0): !
[OK - 2,847 bytes]
SW-ACCESS# reload
# ... Switch restores full config ...
```

---

## 4. Top 12 Technical Interview Questions & Model Answers

### Foundational (Knowledge/Comprehension)
**1. Q: "A switch port shows 'connected' but no blinking LEDs. Walk me through your Layer 1-2 troubleshooting."**  
**A:**  
1. **Physical:** Verify cable continuity (tester), reseat both ends, swap known-good patch cord.  
2. **Interface:** `show interface Gi1/0/5` → check `input errors`, `CRC`, `runts`, `giants`.  
3. **Speed/Duplex:** `show interface status` → confirm both ends `auto/auto` or matched `1000/full`.  
4. **VLAN:** `show interface switchport` → confirm `Access Mode VLAN` exists in `show vlan brief`.  
5. **Spanning Tree:** `show spanning-tree interface Gi1/0/5` → ensure `Forwarding` state, not `Blocking`/`Error-disabled`.  
6. **Port Security:** `show port-security interface Gi1/0/5` → check for `Secure-shutdown` violation.

---

**2. Q: "Explain the difference between `dynamic desirable` and `dynamic auto`. Which is the default?"**  
**A:**  
- **Dynamic Desirable:** Actively sends DTP frames *advertising* willingness to trunk. Will trunk with `trunk`, `desirable`, or `auto` neighbors.  
- **Dynamic Auto:** **Default** on most Catalyst switches. Passively *listens* for DTP frames. Only trunks if neighbor is `trunk` or `desirable`. Two `auto` ports → **access** link.  
- **Security Note:** Both expose VLAN hopping risk. Best practice: `switchport mode access` (hosts) or `switchport mode trunk` + `switchport nonegotiate` (uplinks).

---

**3. Q: "Where does a Cisco switch store the `startup-config`? The running config? The IOS image?"**  
**A:**  
- **startup-config:** NVRAM (`nvram:startup-config`) – non-volatile, survives reload.  
- **running-config:** RAM (`system:running-config`) – volatile, lost on power cycle.  
- **IOS Image:** Flash memory (`flash:.bin`) – non-volatile, executable binary.  
- **VLAN Database:** `flash:vlan.dat` (separate from startup-config on older platforms).

---

### Scenario-Based (Application/Analysis)
**4. Q: "You connect a new AP to Gi1/0/10. It gets an IP but no wireless clients can associate. `show interface Gi1/0/10 switchport` shows `Administrative Mode: dynamic auto`. What’s wrong?"**  
**A:** The AP likely expects a **trunk** (for multiple SSID VLANs) but the port negotiated **access** because both sides default to `auto`. Fix:  
```bash
interface Gi1/0/10
  switchport mode trunk
  switchport nonegotiate
  switchport trunk allowed vlan 10,20,30,99
  spanning-tree portfast trunk
```

---

**5. Q: "A junior admin ran `erase flash:` instead of `erase startup-config`. The switch reloaded and now sits at `switch:`. How do you recover?"**  
**A:**  
1. **ROMMON:** `switch: dir flash:` → confirm empty.  
2. **Set IP:** `switch: set IP_ADDR 192.168.1.2/24` ; `set DEFAULT_ROUTER 192.168.1.1`  
3. **TFTP Boot:** `switch: boot tftp://192.168.1.50/ios/cat9k_iosxe.17.09.01.SPA.bin`  
4. **Once IOS loads:** `copy tftp://.../startup-config startup-config` → `reload`.

---

**6. Q: "Two switches linked via Gi1/0/1. Side A: `mode trunk` + `nonegotiate`. Side B: `mode dynamic desirable`. Link comes up but `show interface trunk` shows zero allowed VLANs. Why?"**  
**A:** **Native VLAN mismatch** or **allowed VLAN list empty**.  
- `nonegotiate` stops DTP, but Side B *sends* DTP. Side A ignores → Side B stays `dynamic desirable` (access).  
- **Fix:** Side B → `switchport mode trunk` + `switchport nonegotiate` + matching `allowed vlan` + `native vlan`.

---

### Troubleshooting/Deep-Dive (Synthesis/Evaluation)
**7. Q: "`show interfaces Gi1/0/5` shows massive `input errors` and `CRC` but `collisions` = 0. What layer? Likely causes?"**  
**A:** **Layer 1 (Physical).** Full-duplex → collisions = 0. CRC/Input errors = signal corruption.  
Causes: Bad patch cable, dirty fiber connector, EMI (unshielded cable near power), failing SFP, speed/duplex mismatch (if half-duplex forced).

---

**8. Q: "You see `%DTP-5-DOMAINMISMATCH` in logs. Explain the security risk and remediation."**  
**A:** DTP domain mismatch means two switches have different `vtp domain` names but DTP still tried to trunk. Risk: **Unauthorized trunk formation** if domains later align or `nonegotiate` missing.  
Remediation:  
1. Harden all ports: `switchport mode access` (hosts) / `mode trunk` + `nonegotiate` (uplinks).  
2. Set `vtp mode transparent` globally.  
3. `dtp disable` on interfaces where trunking never needed.

---

**9. Q: "A switch fails to boot, console shows `monitor: command "boot" not found`. What mode are you in? How to boot IOS?"**  
**A:** **ROMMON (Bootloader)**. The IOS image is either missing, corrupt, or `BOOT` variable unset.  
Steps:  
1. `rommon> dir flash:` → locate `.bin`  
2. `rommon> BOOT=flash:cat9k_iosxe.17.09.01.SPA.bin`  
3. `rommon> boot`  
4. In IOS: `conf t` → `boot system flash:cat9k_iosxe.17.09.01.SPA.bin` → `wr`.

---

**10. Q: "Compare `copy running-config startup-config` vs `write memory` vs `copy running-config nvram:startup-config`."**  
**A:** All three achieve **identical result** (save running → startup).  
- `write memory` / `wr` – Legacy alias, shortest.  
- `copy running-config startup-config` – Standard, explicit, scriptable.  
- `copy running-config nvram:startup-config` – Fully qualified filesystem path (useful for `archive`/`config replace` workflows).

---

**11. Q: "Design a secure access port template for 500+ ports. Include port-security, BPDU guard, DTP suppression, and storm control."**  
**A:**  
```bash
interface range Gi1/0/1-48
  description ACCESS_PORT_TEMPLATE
  switchport mode access
  switchport access vlan 10
  switchport nonegotiate
  spanning-tree portfast
  spanning-tree bpduguard enable
  storm-control broadcast level 1.00
  storm-control multicast level 1.00
  storm-control action shutdown
  port-security maximum 2
  port-security violation restrict
  port-security aging time 2
  port-security aging type inactivity
  port-security
  authentication port-control auto
  dot1x pae authenticator
```

---

**12. Q: "Your manager asks: 'Why disable DTP everywhere? It automates trunks!' Give a 60-second executive answer."**  
**A:** "DTP is a **Cisco-proprietary negotiation protocol** that sends unencrypted frames advertising VLAN topology. An attacker plugging into a `dynamic auto` port can spoof DTP, force a trunk, and sniff/inject traffic across **all VLANs** (VLAN hopping). Disabling DTP (`nonegotiate`) and hard-coding port modes eliminates this attack surface with zero operational downside—trunks are intentional, not accidental."

---

## 5. Quick Revision Cheat Sheet

### 🚨 Layer-1 Triage Flow (Memorize)
```text
NO POWER → Check cord → Outlet → PSU → RMA
NO POST  → Console → ROMMON? → Reseat RAM/Mods → RMA
NO DISPLAY → Console cable → Baud 9600 → Break sequence → confreg 0x2102
PORT DOWN → Cable → SFP → Speed/Duplex → Shutdown/No Shut → Err-disable?
```

### 🔄 DTP Mode Decision Matrix
| Neighbor \ You | **Trunk** | **Desirable** | **Auto** | **Access** |
|----------------|-----------|---------------|----------|------------|
| **Trunk**      | Trunk     | Trunk         | Trunk    | Access     |
| **Desirable**  | Trunk     | Trunk         | Trunk    | Access     |
| **Auto**       | Trunk     | Trunk         | **Access** | Access   |
| **Access**     | Access    | Access        | Access   | Access     |
| **Nonegotiate**| Trunk*    | Access        | Access   | Access     |
*\*Only if `switchport mode trunk` + `nonegotiate` on both sides*

### 💾 File System Quick Reference
| Need to... | Command |
|------------|---------|
| See IOS file | `dir flash: | include .bin` |
| Backup config | `copy run tftp://IP/FILE` |
| Save config | `wr` or `copy run start` |
| View startup | `show startup-config` |
| Erase config | `erase startup-config` |
| Format flash | `format flash:` (⚠️ DESTRUCTIVE) |
| Boot specific IOS | `conf t` → `boot system flash:FILE.bin` |

### 🛡️ Port Security Defaults (Must Know)
| Parameter | Default | Secure Value |
|-----------|---------|--------------|
| Max MACs | 1 | 2-3 (IP Phone + PC) |
| Violation | Shutdown | Restrict (logs + drops) |
| Aging | Disabled | 2 hrs inactivity |
| Sticky MAC | Off | `port-security mac-address sticky` |

### ⌨️ Essential Show Commands (Exam/Interview Ready)
```bash
# Physical/Interface
show interfaces status              # All ports: name, vlan, speed, duplex, state
show interfaces Gi1/0/5 counters errors  # CRC, input/output errors
show interfaces Gi1/0/5 transceiver detail # SFP temp, voltage, RX/TX power

# Trunking/VLAN
show interfaces trunk               # Active trunks, allowed/active VLANs
show interfaces Gi1/0/24 switchport # Admin/Op mode, DTP, VLANs
show dtp interface Gi1/0/24         # DTP neighbor, negotiation state
show vlan brief                     # VLAN ID, Name, Ports

# System/Files
show version                        # IOS version, uptime, config register, boot var
show flash: / dir flash:            # Files, space free
show running-config | section interface  # All interface config
show archive                        # Config rollback points
```

### 📌 Exam/Interview "Gotchas"
1. **`dynamic auto` + `dynamic auto` = ACCESS** (not trunk!)
2. **`nonegotiate` requires `mode trunk`** – cannot use with `dynamic` modes.
3. **`vlan.dat` ≠ `startup-config`** – VLANs 1-1005 stored separately on older switches.
4. **Config register `0x2142`** = Ignore startup-config (password recovery).
5. **`copy run start` saves to NVRAM** – `copy start run` **merges** (does not replace).
6. **Port-security `shutdown` violation** → `err-disable` → requires `shut`/`no shut` or `errdisable recovery cause psecure-violation`.

---

> **Final Trainer Note:**  
> Day-1 is about **muscle memory for safety**. You will touch live gear. The commands above are your seatbelt. Practice the labs until `show interfaces trunk` and `copy run tftp` are reflexes. Next session: **VLAN Design, VTPv3, and EtherChannel**. Bring your console cables.

--- 

*Document Version: 1.0 | Generated: 2026-12-17 | Classification: Internal Training Use Only*