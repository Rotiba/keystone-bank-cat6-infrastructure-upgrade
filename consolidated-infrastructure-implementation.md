# Keystone Bank — Consolidated Eight-Branch Infrastructure Implementation

**Original project:** 2020 | **Portfolio reconstruction:** 2026

**Implementation company:** Heritage Worldwide Synergy Ltd  
**Engineering role:** Lead Network Engineer

## 1. Scope and evidence boundary

The original project replaced legacy Cat5 cabling with Cat6 across eight branches in Northern Nigeria. The following design, schedules, switch examples and acceptance procedures are reconstructed reference materials, not original bank records. Branch names, outlet counts, switch models, VLANs and test results are unconfirmed. No production credentials or addresses are included.

## 2. Standard branch architecture

```mermaid
flowchart LR
    G[Existing gateway] --- S[Access switch]
    S --- P[Cat6 patch panel]
    P --- O[Cat6 wall outlet]
    O --- E[Endpoint]
```

The permanent link runs from the patch panel to the outlet. Patch cords complete the channel. This is a physical topology, not a representation of the bank WAN.

## 3. Eight-branch implementation register

| Site | Reference identifier | Scope | Historical test evidence |
|---|---|---|---|
| Branch 1 | KB-B01 | Cat5 to Cat6 upgrade | Not reproduced |
| Branch 2 | KB-B02 | Cat5 to Cat6 upgrade | Not reproduced |
| Branch 3 | KB-B03 | Cat5 to Cat6 upgrade | Not reproduced |
| Branch 4 | KB-B04 | Cat5 to Cat6 upgrade | Not reproduced |
| Branch 5 | KB-B05 | Cat5 to Cat6 upgrade | Not reproduced |
| Branch 6 | KB-B06 | Cat5 to Cat6 upgrade | Not reproduced |
| Branch 7 | KB-B07 | Cat5 to Cat6 upgrade | Not reproduced |
| Branch 8 | KB-B08 | Cat5 to Cat6 upgrade | Not reproduced |

## 4. Reference rack layout

Example 12U cabinet, subject to equipment dimensions, ventilation, load and manufacturer requirements. Not an actual branch inventory.

| Rack position | Example allocation |
|---|---|
| U12 | 24-port Cat6 patch panel |
| U11 | Horizontal cable manager |
| U10 | 24-port access switch |
| U9 | Cable manager |
| U8–U4 | Reserved / existing equipment |
| U3–U1 | UPS if rack-rated and suitable |

Provide strain relief, appropriate bonding, airflow, safe power distribution and accessible service loops.

## 5. Consolidated patch panel and outlet schedule

The following four example links per branch illustrate the naming convention only; they do not represent actual quantities. Expand the schedule after a site survey.

| Branch | Patch panel port | Outlet ID | Switch port (example) | Test status |
|---|---|---|---|---|
| B01 | PP01-01 | KB-B01-TO01 | Gi0/1 | Pending |
| B01 | PP01-02 | KB-B01-TO02 | Gi0/2 | Pending |
| B01 | PP01-03 | KB-B01-TO03 | Gi0/3 | Pending |
| B01 | PP01-04 | KB-B01-TO04 | Gi0/4 | Pending |
| B02 | PP01-01 | KB-B02-TO01 | Gi0/1 | Pending |
| B02 | PP01-02 | KB-B02-TO02 | Gi0/2 | Pending |
| B02 | PP01-03 | KB-B02-TO03 | Gi0/3 | Pending |
| B02 | PP01-04 | KB-B02-TO04 | Gi0/4 | Pending |
| B03 | PP01-01 | KB-B03-TO01 | Gi0/1 | Pending |
| B03 | PP01-02 | KB-B03-TO02 | Gi0/2 | Pending |
| B03 | PP01-03 | KB-B03-TO03 | Gi0/3 | Pending |
| B03 | PP01-04 | KB-B03-TO04 | Gi0/4 | Pending |
| B04 | PP01-01 | KB-B04-TO01 | Gi0/1 | Pending |
| B04 | PP01-02 | KB-B04-TO02 | Gi0/2 | Pending |
| B04 | PP01-03 | KB-B04-TO03 | Gi0/3 | Pending |
| B04 | PP01-04 | KB-B04-TO04 | Gi0/4 | Pending |
| B05 | PP01-01 | KB-B05-TO01 | Gi0/1 | Pending |
| B05 | PP01-02 | KB-B05-TO02 | Gi0/2 | Pending |
| B05 | PP01-03 | KB-B05-TO03 | Gi0/3 | Pending |
| B05 | PP01-04 | KB-B05-TO04 | Gi0/4 | Pending |
| B06 | PP01-01 | KB-B06-TO01 | Gi0/1 | Pending |
| B06 | PP01-02 | KB-B06-TO02 | Gi0/2 | Pending |
| B06 | PP01-03 | KB-B06-TO03 | Gi0/3 | Pending |
| B06 | PP01-04 | KB-B06-TO04 | Gi0/4 | Pending |
| B07 | PP01-01 | KB-B07-TO01 | Gi0/1 | Pending |
| B07 | PP01-02 | KB-B07-TO02 | Gi0/2 | Pending |
| B07 | PP01-03 | KB-B07-TO03 | Gi0/3 | Pending |
| B07 | PP01-04 | KB-B07-TO04 | Gi0/4 | Pending |
| B08 | PP01-01 | KB-B08-TO01 | Gi0/1 | Pending |
| B08 | PP01-02 | KB-B08-TO02 | Gi0/2 | Pending |
| B08 | PP01-03 | KB-B08-TO03 | Gi0/3 | Pending |
| B08 | PP01-04 | KB-B08-TO04 | Gi0/4 | Pending |

## 6. Installation and termination

1. Survey and record existing connections, cable routes and service dependencies.
2. Obtain approved change window and agree rollback arrangements.
3. Install suitable Cat6 components and containment; preserve fire barriers and approved power separation.
4. Observe manufacturer pulling tension and bend radius; avoid crushing and excessive untwisting.
5. Terminate both ends consistently using the component manufacturer's T568B markings.
6. Label both ends, patch panel and outlet; update the schedule.
7. Certify each permanent link before migration. Keep the permanent link within 90 m and the standard channel within 100 m.
8. Migrate endpoints in approved batches; verify service and retain a rollback path.

| Pin | T568B colour |
|---|---|
| 1 | White/orange |
| 2 | Orange |
| 3 | White/green |
| 4 | Blue |
| 5 | White/blue |
| 6 | Green |
| 7 | White/brown |
| 8 | Brown |

## 7. Consolidated reference switch configurations

The following eight independent examples assume a Cisco IOS switch with Gi0/1–24 interfaces, an existing authorised access VLAN 10 and a single uplink on Gi0/24. These are lab choices, not historical bank configurations. Do not apply them to production or overwrite existing VLAN, trunk, authentication or security policies. Verify interface naming and upstream VLAN compatibility first. Apply only the intended device section in a lab. Unused ports are shut down in this example; verify actual port usage before any change.

### Branch 1 — reference switch

```ios
configure terminal
hostname KB-B01-SW01
vlan 10
 name LAB-DATA
exit
interface range GigabitEthernet0/1 - 4
 description LAB-DATA-OUTLETS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range GigabitEthernet0/5 - 23
 description LAB-UNUSED
 shutdown
exit
interface GigabitEthernet0/24
 description LAB-UPLINK-ACCESS-VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
end
```

### Branch 2 — reference switch

```ios
configure terminal
hostname KB-B02-SW01
vlan 10
 name LAB-DATA
exit
interface range GigabitEthernet0/1 - 4
 description LAB-DATA-OUTLETS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range GigabitEthernet0/5 - 23
 description LAB-UNUSED
 shutdown
exit
interface GigabitEthernet0/24
 description LAB-UPLINK-ACCESS-VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
end
```

### Branch 3 — reference switch

```ios
configure terminal
hostname KB-B03-SW01
vlan 10
 name LAB-DATA
exit
interface range GigabitEthernet0/1 - 4
 description LAB-DATA-OUTLETS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range GigabitEthernet0/5 - 23
 description LAB-UNUSED
 shutdown
exit
interface GigabitEthernet0/24
 description LAB-UPLINK-ACCESS-VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
end
```

### Branch 4 — reference switch

```ios
configure terminal
hostname KB-B04-SW01
vlan 10
 name LAB-DATA
exit
interface range GigabitEthernet0/1 - 4
 description LAB-DATA-OUTLETS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range GigabitEthernet0/5 - 23
 description LAB-UNUSED
 shutdown
exit
interface GigabitEthernet0/24
 description LAB-UPLINK-ACCESS-VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
end
```

### Branch 5 — reference switch

```ios
configure terminal
hostname KB-B05-SW01
vlan 10
 name LAB-DATA
exit
interface range GigabitEthernet0/1 - 4
 description LAB-DATA-OUTLETS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range GigabitEthernet0/5 - 23
 description LAB-UNUSED
 shutdown
exit
interface GigabitEthernet0/24
 description LAB-UPLINK-ACCESS-VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
end
```

### Branch 6 — reference switch

```ios
configure terminal
hostname KB-B06-SW01
vlan 10
 name LAB-DATA
exit
interface range GigabitEthernet0/1 - 4
 description LAB-DATA-OUTLETS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range GigabitEthernet0/5 - 23
 description LAB-UNUSED
 shutdown
exit
interface GigabitEthernet0/24
 description LAB-UPLINK-ACCESS-VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
end
```

### Branch 7 — reference switch

```ios
configure terminal
hostname KB-B07-SW01
vlan 10
 name LAB-DATA
exit
interface range GigabitEthernet0/1 - 4
 description LAB-DATA-OUTLETS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range GigabitEthernet0/5 - 23
 description LAB-UNUSED
 shutdown
exit
interface GigabitEthernet0/24
 description LAB-UPLINK-ACCESS-VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
end
```

### Branch 8 — reference switch

```ios
configure terminal
hostname KB-B08-SW01
vlan 10
 name LAB-DATA
exit
interface range GigabitEthernet0/1 - 4
 description LAB-DATA-OUTLETS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range GigabitEthernet0/5 - 23
 description LAB-UNUSED
 shutdown
exit
interface GigabitEthernet0/24
 description LAB-UPLINK-ACCESS-VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
end
```

## 8. Verification and acceptance

Use the following read-only commands on compatible Cisco IOS devices:

```ios
show interfaces status
show interfaces counters errors
show vlan brief
show mac address-table
show spanning-tree
show logging
```

| Check | Acceptance criterion | Reference status |
|---|---|---|
| Wiremap | No opens, shorts, reversals or split pairs | Pending |
| Length | Within applicable permanent-link/channel limit | Pending |
| Cat6 certification | PASS against selected Cat6 test limit | Pending |
| Insertion loss, NEXT, return loss | Within selected test limit | Pending |
| Outlet labels | Match patch panel and register | Pending |
| Ethernet link | Expected negotiated speed and duplex | Pending |
| Service verification | Approved endpoint and application tests pass | Pending |
| Rack inspection | Secure mounting, cable management and airflow | Pending |

Continuity and link speed alone do not prove Cat6 compliance. Use a suitable calibrated field certifier and retain per-link results.

## 9. Migration and rollback

Record the original patching and configuration securely. Pre-test replacement links, migrate in small batches and verify approved services. If a critical service fails, stop migration and restore the previous authorised connection where available. Escalate unresolved faults and record the outcome. Save switch configuration only after approved verification.

## 10. Handover register

For each of the eight branches, retain the approved outlet schedule, as-built layout, certification reports, change record, outstanding defects and authorised acceptance. Do not publish bank-specific records. All reference validation remains pending; no historical certification pass is claimed.

## 11. Author

Rotiba Oluwafemi David — Lead Network Engineer, Heritage Worldwide Synergy Ltd.
