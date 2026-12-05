# Keystone Bank - Structured Cabling Technical Documentation

## 1. Project Information

- Client: Keystone Bank, Nigeria
- Company: Heritage Worldwide Synergy Ltd
- Role: Lead Network Engineer
- Original Project Year: 2020
- Portfolio Documentation: 2026
- Project Coverage: Eight branches in Northern Nigeria
- Existing Infrastructure: Cat5
- Upgraded Infrastructure: Cat6

## 2. Technical Overview

The original commercial project involved upgrading
legacy Cat5 structured cabling infrastructure to
Cat6 across eight Keystone Bank branches.

This document presents reconstructed technical
procedures and engineering reference materials.

## 3. Structured Cabling Architecture

The reference infrastructure uses a hierarchical
star topology.

Typical connectivity path:

    Existing Router or Firewall
              |
        Ethernet Switch
              |
        Cat6 Patch Cord
              |
        Cat6 Patch Panel
              |
        Horizontal Cat6 Cable
              |
        RJ45 Data Outlet
              |
        Endpoint Patch Cord
              |
        Network Endpoint

This architecture supports centralised cable
management and simplifies network maintenance.

## 4. Technical Standards

The reference implementation considers:

- ANSI/TIA-568: Structured cabling.
- ANSI/TIA-569: Telecommunications pathways.
- ANSI/TIA-606: Infrastructure administration.
- ANSI/TIA-607: Bonding and grounding.
- ISO/IEC 11801: Generic cabling systems.
- IEEE 802.3: Ethernet networking.

Historical compliance with these standards has
not been independently verified.

## 5. Cat6 Technical Specifications

| Parameter | Reference Specification |
|---|---|
| Cable Category | Category 6 |
| Frequency | 250 MHz |
| Conductor Pairs | Four twisted pairs |
| Typical Connector | RJ45 |
| Permanent Link | Maximum 90 metres |
| Channel Length | Maximum 100 metres |
| Gigabit Ethernet | Supported |
| 10 Gigabit Ethernet | Up to 55 metres under suitable conditions |

The channel length includes equipment and
work-area patch cords.

Cable performance depends on installation
quality and the complete cabling channel.

## 6. T568B Termination Standard

| Pin | Wire Colour |
|---|---|
| 1 | White/Orange |
| 2 | Orange |
| 3 | White/Green |
| 4 | Blue |
| 5 | White/Blue |
| 6 | Green |
| 7 | White/Brown |
| 8 | Brown |

Reference termination procedure:

1. Remove the required outer cable jacket.
2. Maintain pair twists close to termination.
3. Arrange conductors according to T568B.
4. Terminate conductors using suitable tools.
5. Secure the cable strain relief.
6. Inspect the termination.
7. Perform wiremap and certification testing.

Follow the connector manufacturer's instructions.

Use the same wiring scheme at both ends.

The original project's termination scheme has
not been independently confirmed.

## 7. Installation Best Practices

- Avoid excessive cable pulling tension.
- Maintain manufacturer-specified bend radius.
- Avoid crushing or twisting network cables.
- Maintain suitable separation from electrical cables.
- Use appropriate cable containment.
- Avoid unnecessary cable joints.
- Maintain pair twists during termination.
- Protect cables against physical damage.
- Use suitable fire-stopping systems.
- Label both ends of every permanent link.
- Maintain accurate cable schedules.
- Follow applicable building and safety regulations.

## 8. Cable Testing and Certification

Three levels of copper cabling assessment:

### Verification

Confirms basic physical connectivity.

Typical checks:

- Wiremap
- Continuity
- Open circuits
- Short circuits
- Reversed pairs
- Split pairs

### Qualification

Determines whether a cabling link can support
a particular network application or data rate.

### Certification

Measures cabling performance against a selected
industry standard and cable category.

Certification requires suitable calibrated
certification equipment and test adapters.

## 9. Fluke Networks Testing Principles

Example certification equipment:

- Fluke Networks DSX CableAnalyzer series.
- Compatible permanent-link test adapters.
- Compatible channel test adapters.

These are reference equipment examples, not
confirmed tools used during the original project.

### Certification Procedure

1. Confirm tester calibration status.
2. Select the applicable Cat6 test standard.
3. Select permanent-link or channel testing.
4. Connect the main and remote test units.
5. Enter the correct cable identification.
6. Run the automated certification test.
7. Review individual measurement results.
8. Investigate any failed parameters.
9. Rectify identified installation faults.
10. Retest the affected link.
11. Save the final certification report.

## 10. Cable Certification Parameters

| Parameter | Purpose |
|---|---|
| Wiremap | Verifies conductor connectivity |
| Length | Measures cable link length |
| Insertion Loss | Measures signal attenuation |
| NEXT | Measures near-end crosstalk |
| PSNEXT | Measures combined near-end crosstalk |
| ACR-N | Compares NEXT and insertion loss |
| ACR-F | Evaluates far-end crosstalk performance |
| Return Loss | Measures reflected signal energy |
| Propagation Delay | Measures signal travel time |
| Delay Skew | Measures delay differences between pairs |
| Loop Resistance | Measures conductor resistance |

Acceptance limits depend on the selected
certification standard and test configuration.

A basic continuity test does not establish
Cat6 certification compliance.

## 11. Physical Network Troubleshooting

### Scenario 1 - No Network Connectivity

Possible causes:

- Damaged patch cord.
- Open circuit.
- Incorrect cable termination.
- Disabled switch port.
- Incorrect patch panel connection.
- Faulty network interface.

Troubleshooting procedure:

1. Inspect physical connections.
2. Check network interface link indicators.
3. Verify switch port status.
4. Replace suspect patch cords.
5. Confirm patch panel mapping.
6. Perform cable wiremap testing.
7. Investigate termination faults.
8. Retest network connectivity.

### Scenario 2 - Link Negotiates at 100 Mbps

Possible causes:

- Damaged cable pairs.
- Incorrect termination.
- Unsupported network equipment.
- Speed or duplex configuration mismatch.
- Faulty patch cord.

Troubleshooting procedure:

1. Verify endpoint capabilities.
2. Verify switch port capabilities.
3. Check speed and duplex settings.
4. Test all four cable pairs.
5. Replace defective patch cords.
6. Certify the permanent link where appropriate.

### Scenario 3 - Intermittent Connectivity

Possible causes:

- Loose RJ45 termination.
- Excessive cable bending.
- Damaged cable conductors.
- Electrical interference.
- Faulty switch port.
- Poor patch panel connection.

Inspect the affected link, review interface
error counters and perform cable testing.

### Scenario 4 - Failed NEXT Test

Possible causes:

- Excessive untwisting of cable pairs.
- Poor termination workmanship.
- Incorrect connector category.
- Damaged cable.
- Unsuitable installation practices.

Inspect and reterminate affected connections
where appropriate, then repeat certification.

### Scenario 5 - Excessive Insertion Loss

Possible causes:

- Excessive cable length.
- Poor-quality cabling components.
- Damaged conductors.
- Incorrect patch cords.
- Unsuitable environmental conditions.

Verify cable length and component compatibility
before replacing affected infrastructure.

## 12. Cisco Switch Verification

Example Cisco IOS commands:

    show interfaces status
    show interfaces counters errors
    show interfaces description
    show interfaces FastEthernet0/1
    show interfaces GigabitEthernet0/1
    show mac address-table
    show vlan brief
    show spanning-tree
    show port-security
    show logging
    show inventory
    show version

These commands support physical connectivity,
interface troubleshooting and Layer 2 verification.

Command availability depends on the installed
switch model and Cisco IOS version.

## 13. Network Rack Quality Assurance

Inspect the following:

- Rack stability and mounting.
- Patch panel installation.
- Switch mounting.
- Horizontal cable management.
- Vertical cable management.
- Cable bend radius.
- Equipment ventilation.
- Cable identification.
- Power cable separation.
- Rack bonding and grounding.
- Accessibility for maintenance.
- Appropriate equipment load capacity.

UPS equipment must be supported by a rack or
shelf rated for its weight.

## 14. Cable Identification and Administration

Reference naming convention:

    KB-B01-PP01-P01

Where:

- KB: Keystone Bank reference project.
- B01: Branch 1.
- PP01: Patch panel 1.
- P01: Patch panel port 1.

Example outlet identification:

    KB-B01-DO001

The naming convention is illustrative and
does not reproduce original bank records.

Every cable identification should correspond
to the patch panel and outlet schedule.

## 15. Risk Assessment and Method Statement

RAMS means Risk Assessment and Method Statement.

### Reference Risk Register

| Hazard | Potential Risk | Control Measure |
|---|---|---|
| Working at height | Falls | Suitable access equipment |
| Electrical services | Electric shock | Safe separation and isolation |
| Cable pulling | Manual handling injury | Suitable pulling techniques |
| Drilling | Dust and concealed services | Survey and suitable controls |
| Loose cables | Trips | Maintain clear work areas |
| Network migration | Service interruption | Approved change window |
| Rack equipment | Crush or lifting injury | Suitable lifting arrangements |
| Building materials | Hazardous exposure | Check building records |
| Fire compartment penetration | Fire spread | Approved fire stopping |

This is an illustrative risk register and not
a substitute for a site-specific assessment.

### Reference Method Statement

1. Obtain site access authorisation.
2. Conduct a site-specific risk assessment.
3. Identify existing network services.
4. Agree the implementation schedule.
5. Establish a safe working area.
6. Install approved cable containment.
7. Install and terminate Cat6 cabling.
8. Label the installed infrastructure.
9. Perform cable testing.
10. Complete authorised network migration.
11. Verify operational connectivity.
12. Remove waste and restore the work area.
13. Complete technical handover.

## 16. Network Migration and Rollback

Before migration:

- Record existing patch panel connections.
- Document affected network services.
- Confirm approved maintenance windows.
- Preserve existing switch configurations.
- Prepare replacement infrastructure.
- Agree acceptance and rollback criteria.

During migration:

- Move connections in controlled stages.
- Verify connectivity after each stage.
- Record changes and unexpected incidents.
- Escalate operational issues promptly.

Rollback:

- Restore previous connections where safe
  and physically possible.
- Restore approved switch configurations
  if changes were made.
- Use an agreed alternative recovery plan
  if legacy cabling has already been removed.
- Verify service restoration.
- Document the incident.

## 17. Eight-Branch Validation Register

| Branch | Wiremap | Cat6 Certification | Connectivity | Evidence Status |
|---|---|---|---|---|
| Branch 1 | Pending | Pending | Pending | Not reproduced |
| Branch 2 | Pending | Pending | Pending | Not reproduced |
| Branch 3 | Pending | Pending | Pending | Not reproduced |
| Branch 4 | Pending | Pending | Pending | Not reproduced |
| Branch 5 | Pending | Pending | Pending | Not reproduced |
| Branch 6 | Pending | Pending | Pending | Not reproduced |
| Branch 7 | Pending | Pending | Pending | Not reproduced |
| Branch 8 | Pending | Pending | Pending | Not reproduced |

This register relates to portfolio validation.

It does not indicate that the original commercial
installation failed testing or remained incomplete.

Original certification records are not included.

## 18. Technical Handover Requirements

A complete structured cabling handover should include:

- As-built infrastructure drawings.
- Cable identification register.
- Patch panel schedules.
- Data outlet schedules.
- Cable certification reports.
- Equipment inventory.
- Installation inspection records.
- Network connectivity test results.
- Outstanding defect register.
- Approved change records.
- Maintenance recommendations.
- Client acceptance documentation.

These are reference handover requirements rather
than reproduced historical project documents.

## 19. Preventive Maintenance

Recommended maintenance activities:

- Inspect patch cords periodically.
- Review switch interface error counters.
- Investigate intermittent connectivity.
- Maintain accurate cable identification.
- Inspect network cabinet ventilation.
- Review rack equipment condition.
- Replace damaged cabling components.
- Maintain updated patch panel schedules.
- Retest modified permanent links.
- Maintain secure infrastructure records.

## 20. Modern Infrastructure Recommendations

Future infrastructure upgrades may consider:

- Cat6A structured cabling.
- 10 Gigabit Ethernet.
- Fibre-optic backbone connectivity.
- Managed enterprise access switches.
- Power over Ethernet.
- Network access control.
- Network segmentation.
- Redundant network uplinks.
- Digital certification management.
- Centralised infrastructure monitoring.

These are modern recommendations, not claims
about the original 2020 installation.

## 21. Consolidated Implementation Reference

All eight branch reference implementations are
documented in a single file:

[Consolidated Infrastructure Implementation](consolidated-infrastructure-implementation.md)

The file includes reference rack layouts,
cable schedules and switch configurations.

## 22. Documentation Disclaimer

The original commercial project was undertaken
in 2020 through Heritage Worldwide Synergy Ltd.

This technical documentation was reconstructed
in 2026 for professional portfolio purposes.

Branch labels, equipment examples, rack layouts,
testing procedures and configuration examples
are illustrative reference materials.

No confidential production network information,
bank customer data or original certification
records are included.

Independent validation of the reconstructed
reference materials remains pending.

## 23. Author

Rotiba Oluwafemi David

Lead Network Engineer
Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development
Ulster University, United Kingdom
