# Keystone Bank - Enterprise Cat6 Infrastructure Upgrade

![Infrastructure](https://img.shields.io/badge/Infrastructure-Structured_Cabling-blue)
![Cabling](https://img.shields.io/badge/Cabling-Cat6-green)
![Locations](https://img.shields.io/badge/Locations-8_Branches-orange)
![Project](https://img.shields.io/badge/Original_Project-2020-blue)
![Documentation](https://img.shields.io/badge/Documentation-2026-green)

## 1. Project Overview

This repository documents an enterprise structured cabling
infrastructure upgrade undertaken for Keystone Bank,
Nigeria, through Heritage Worldwide Synergy Ltd in 2020.

The project involved replacing legacy Category 5 (Cat5)
network cabling with Category 6 (Cat6) infrastructure
across eight bank branches in Northern Nigeria.

The objective was to modernise the physical network
infrastructure, improve network reliability and provide
a foundation for higher-speed Ethernet connectivity.

This repository presents reconstructed technical
documentation based on the original commercial
engineering project.

## 2. Project Information

| Item | Description |
|---|---|
| Client | Keystone Bank, Nigeria |
| Implementation Company | Heritage Worldwide Synergy Ltd |
| Engineering Role | Lead Network Engineer |
| Original Project Year | 2020 |
| Portfolio Documentation | 2026 |
| Geographical Coverage | Northern Nigeria |
| Total Locations | Eight Branches |
| Existing Infrastructure | Cat5 |
| Upgraded Infrastructure | Cat6 |
| Network Architecture | Structured Star Topology |
| Engineering Focus | Physical Network Infrastructure |

## 3. Project Objectives

- Replace legacy Cat5 network cabling with Cat6.
- Improve physical network infrastructure reliability.
- Support Gigabit Ethernet connectivity.
- Improve cable organisation and maintainability.
- Reduce physical connectivity faults.
- Support future network infrastructure expansion.
- Minimise operational disruption during upgrades.

## 4. Multi-Site Project Scope

```mermaid
flowchart TD
    KB["Keystone Bank Infrastructure Upgrade"]
    KB --> B1["Branch 1"]
    KB --> B2["Branch 2"]
    KB --> B3["Branch 3"]
    KB --> B4["Branch 4"]
    KB --> B5["Branch 5"]
    KB --> B6["Branch 6"]
    KB --> B7["Branch 7"]
    KB --> B8["Branch 8"]
```

The diagram represents the eight-branch project scope,
not the bank's production WAN topology.

Generic branch labels are used because the original
branch names have not been confirmed.

## 5. Typical Branch Infrastructure Architecture

```mermaid
flowchart TD
    RTR["Existing Router or Firewall"]
    SW["Enterprise LAN Switch"]
    PP["Cat6 Patch Panel"]

    RTR --> SW
    SW --> PP

    PP --> O1["Cat6 Data Outlet 1"]
    PP --> O2["Cat6 Data Outlet 2"]
    PP --> O3["Cat6 Data Outlet 3"]
    PP --> O4["Cat6 Data Outlet 4"]

    O1 --> PC1["Workstation"]
    O2 --> PC2["Workstation"]
    O3 --> PR["Network Printer"]
    O4 --> DEV["Network Device"]
```

This diagram illustrates a typical branch structured
cabling design.

The router, firewall, switch and endpoint arrangements
are reference examples rather than verified historical
equipment inventories.

## 6. Cat5 and Cat6 Technology Comparison

| Feature | Cat5 | Cat6 |
|---|---|---|
| Rated Frequency | 100 MHz | 250 MHz |
| Typical Ethernet Application | 100 Mbps | 1 Gbps |
| Gigabit Ethernet | Possible on compliant links | Supported |
| 10 Gigabit Ethernet | Not specified | Up to 55 metres under suitable conditions |
| Maximum Standard Channel | 100 metres | 100 metres |
| Crosstalk Performance | Lower | Improved |

Actual network performance depends on cable quality,
installation standards, connected equipment and
certification results.

## 7. Engineering Responsibilities

As Lead Network Engineer, my responsibilities included:

- Physical network infrastructure assessment.
- Structured cabling upgrade planning.
- Replacement of legacy Cat5 cabling.
- Cat6 infrastructure installation.
- Multi-site implementation coordination.
- Physical network connectivity troubleshooting.
- Technical implementation and support.

## 8. Reference Infrastructure Components

The standardised branch reference design includes:

- Cat6 copper Ethernet cables.
- Cat6 patch panels.
- RJ45 keystone modules.
- Network data outlets.
- Cat6 patch cords.
- Network cabinets and racks.
- Horizontal and vertical cable managers.
- Ethernet access switches.
- Cable containment and trunking.
- Cable identification labels.

The exact equipment brands, models and quantities
used in the original project are not documented here.

## 9. Reference Implementation Methodology

### Phase 1 - Site Assessment

- Inspect existing network infrastructure.
- Identify legacy cable routes.
- Review network cabinet conditions.
- Identify existing data outlets.
- Assess cable containment requirements.
- Review operational risks.

### Phase 2 - Infrastructure Planning

- Develop a structured cabling layout.
- Identify patch panel requirements.
- Plan cable routes.
- Establish cable identification conventions.
- Plan installation and migration activities.

### Phase 3 - Cat6 Installation

- Install Cat6 horizontal cabling.
- Maintain appropriate cable bend radius.
- Avoid excessive cable pulling tension.
- Maintain appropriate separation from power cables.
- Install and terminate data outlets.
- Terminate cables at patch panels.

### Phase 4 - Rack Organisation

- Organise patch panels.
- Install cable management accessories.
- Arrange network patch cords.
- Label network connections.
- Maintain appropriate equipment ventilation.

### Phase 5 - Testing and Verification

- Perform wiremap testing.
- Verify cable continuity.
- Check for termination faults.
- Verify network connectivity.
- Evaluate link speed.
- Perform Cat6 certification where suitable
  certification equipment is available.

### Phase 6 - Handover

- Prepare cable identification records.
- Document infrastructure changes.
- Record test results.
- Review installation quality.
- Complete technical handover.

These phases represent a reconstructed reference
implementation methodology, not original project records.

## 10. Structured Cabling Standards

The reference implementation considers:

- ANSI/TIA-568 structured cabling standards.
- ANSI/TIA-569 telecommunications pathways and spaces.
- ANSI/TIA-606 infrastructure administration.
- ISO/IEC 11801 generic cabling standards.
- IEEE 802.3 Ethernet standards.

These standards provide technical guidance for the
reference documentation.

Historical compliance and certification records
have not been independently verified.

## 11. T568B Termination Reference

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

Use a consistent termination scheme at both ends
of each permanent link.

T568B is selected for the reconstructed reference
design. The original termination scheme is unconfirmed.

## 12. Consolidated Infrastructure Implementation

[Consolidated Infrastructure Implementation](consolidated-infrastructure-implementation.md)

All eight branches are documented within one
consolidated implementation file.

The file covers:

- Eight-branch implementation register.
- Standardised branch infrastructure design.
- Cable routing and containment.
- Patch panel organisation.
- Rack layout.
- Data outlet termination.
- Cable identification conventions.
- Reference switch port configuration.
- Infrastructure migration procedures.
- Installation quality checks.

## 13. Technical Documentation

[Technical Documentation](technical-documentation.md)

The consolidated technical documentation covers:

- Structured cabling principles.
- Cat6 installation requirements.
- Cable testing and certification.
- Physical network troubleshooting.
- Network performance verification.
- Health and safety considerations.
- Risk assessment and method statements.
- Quality assurance.
- Technical handover procedures.

## 14. Technical Skills Demonstrated

- Enterprise structured cabling.
- Physical network infrastructure.
- Cat5 to Cat6 infrastructure migration.
- Multi-site network implementation.
- Layer 1 network troubleshooting.
- Ethernet connectivity.
- Network rack organisation.
- Patch panel management.
- Infrastructure planning.
- Technical documentation.
- Network infrastructure maintenance.

## 15. Modernisation Recommendations

For future enterprise infrastructure upgrades,
the following technologies should be evaluated:

- Cat6A structured cabling.
- 10 Gigabit Ethernet.
- Fibre-optic backbone infrastructure.
- Power over Ethernet.
- Managed enterprise access switches.
- Network segmentation.
- Centralised infrastructure monitoring.
- Intelligent patch panel management.
- Redundant network uplinks.
- Digital cable certification records.

These are modern recommendations rather than claims
of technologies implemented during the 2020 project.

## 16. Repository Structure

```text
keystone-bank-cat6-infrastructure-upgrade/
|
|-- README.md
|-- LICENSE
|-- consolidated-infrastructure-implementation.md
|-- technical-documentation.md
```

All eight branch reference implementations are
consolidated into one file to simplify documentation
and repository maintenance.
## 17. Portfolio Development Status

- [x] Repository creation
- [x] Project overview
- [x] Multi-site project architecture
- [x] Reference branch infrastructure design
- [x] Consolidated infrastructure implementation
- [x] Consolidated technical documentation
- [ ] Final technical content review
- [ ] Independent reference design validation

## 18. Documentation Disclaimer

The original commercial engineering project was
undertaken in 2020.

This GitHub repository was created in 2026 to
document professional engineering experience.

The infrastructure diagrams, equipment layouts,
branch labels and technical implementation examples
are reconstructed reference materials.

No confidential bank network information, customer
data, production credentials or restricted
infrastructure records are included.

Original cable certification results, equipment
inventories and branch-specific quantities have
not been reproduced.

The repository is an independent professional
engineering portfolio and is not an official
Keystone Bank publication.

## 19. Author

**Rotiba Oluwafemi David**

Lead Network Engineer

Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development

Ulster University, United Kingdom

### Professional Focus

- Enterprise Network Infrastructure
- Structured Cabling
- Data Centre Infrastructure
- Cisco Routing and Switching
- Network Security
- Fibre-Optic Infrastructure
- Cloud Infrastructure
- Technical Project Implementation
