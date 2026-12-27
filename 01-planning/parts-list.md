
# Project Athena - Hardware & Purchase Inventory

This document tracks hardware selection, procurement, delivery, installation, configuration, and testing throughout the Project Athena custom cybersecurity workstation build.

**Last Updated:** December 27, 2026

## Purchased Core Components

| Component | Manufacturer/Model | Status | Order Date | Selection Notes |
|---|---|---|---|---|
| Case | Lian Li O11 Vision Compact - Black | Installed | 09-04-2026 | Tempered-glass ATX mid-tower chassis |
| CPU Cooler | Thermalright Phantom Spirit 120 SE ARGB | Installed | 09-04-2026 | Dual-tower air cooler with 7 heat pipes and ARGB |
| Power Supply | Corsair RM850e 850W | Installed | 09-04-2026 | ATX 3.1 compatible, fully modular, Cybenetics Gold |
| Motherboard | MSI MAG B850 TOMAHAWK MAX WIFI | Installed | 09-11-2026 | AM5 platform, DDR5 support, connectivity, and expansion |
| CPU | AMD Ryzen 9 9900X | Installed | 10-11-2026 | 12 cores and 24 threads for virtualization and multitasking |
| Storage | Predator GM7000 2TB NVMe SSD | Installed | 10-11-2026 | PCIe Gen4 x4 with DRAM cache |
| Memory (RAM) | G.SKILL Trident Z5 RGB 64GB (2 x 32GB) DDR5-6000 CL36 | Installed | 11-26-2026 | Capacity for multiple simultaneous virtual machines |
| GPU | PNY NVIDIA GeForce RTX 5060 Ti EPIC-X RGB OC 16GB GDDR7 Dual Fan | Installed | 12-05-2026 | Graphics acceleration, AI workloads, and future technical projects |

## Additional Hardware and Workstation Expansion

| Component | Status | Selection Considerations |
|---|---|---|
| Project Hermes - Dell OptiPlex 7060 Micro | Installed and Operational | Independent Windows workstation replacing the orginal thin client configuration. Provides separate computing resources, user environment, and wireless network connectivity. |

## Hardware Purchase Costs

| Component | Retailer | Price Before Tax | Order Total |
|---|---|---:|---:|
| Case | Newegg | $124.99 | $135.30 |
| CPU Cooler | Newegg | $56.90 | $60.74 |
| Power Supply | Newegg | $119.00 | $128.82 |
| Motherboard | MSI | $188.99 | $204.11 |
| CPU | Amazon | $328.00 | $350.14 |
| Storage | Amazon | $329.99 | $352.26 |
| Memory (RAM) | Newegg | $989.99 | $1,071.66 |
| GPU | Best Buy | $849.99 | $907.36 |
| Project Hermes | eBay | $219.99 | $234.84 |


**Total Athena Core Hardware Expenditure:** $3,210.39

**Total Hermes Hardware Expenditure:** $234.84

**Combined Workstation Hardware Expenditure:** $3,445.23




*Totals reflect documented hardware purchase costs for Project Athena and Project Hermes. Case and power supply taxes were allocated proportionally from their combined Newegg receipt. CPU sales tax was estimated proportionally from a multi-item Amazon order, excluding unrelated merchandise. Additional accessories are excluded.*


## Independent Dual-Workstation Configuration

The original centralized computing architecture was revised to implement two independent workstations, Project Athena and Project Hermes. Each system operates with dedicated hardware, its own operating system, and independent user resources while sharing the home wireless network.

### Primary Workstation - Project Athena    

- Cybersecurity labs and Security+ prepartation
- Virtual machine management
- Technical research and documentation
- AI workloads
- System administration
- Software Development and version control
- Hardware monitoring and performance testing

### Secondary Workstation - Project Hermes

- Independent Windows user environment
- Intel Core i5-8500T processor
- 16GB RAM and 256GB NVMe SSD
- Dedicated display, keyboard, and mouse
- Wireless network connectivity
- Personal email and web browsing
- Separate computing resources and user accounts
- No company email or business data stored on the system

### Configuration Objectives

- Maintain independent workstation functionality
- Configure secure wireless network connectivity
- Implement authentication and least privilege
- Maintain separate user environments
- Reduce dependency on a centralized host
- Verify operating system activation and licensing
- Validate hardware functionality and system performance
- Document configuration and troubleshooting procedures
- Evaluate network segmentation for cybersecurity labs

## Project Milestones

### Hardware Procurement

- [x] Research hardware requirements
- [x] Select all eight core components
- [x] Complete core hardware purchases
- [x] Receive all core hardware components
- [x] Evaluate thin client and independent workstation options
- [x] Purchase and receive Project Hermes

### Assembly and System Configuration

- [x] Prepare ESD-safe workspace
- [x] Complete pre-assembly hardware inspection
- [x] Assemble workstation
- [x] Complete initial POST
- [x] Configure BIOS/UEFI
- [x] Install operating system and drivers
- [x] Establish wireless network connectivity
- [x] Verify core hardware recognition
- [x] Install GitHub Desktop, Git, and Visual Studio Code
- [x] Verify Git and VS Code integration
- [ ] Perform comprehensive stability and performance testing

### Virtualization and Cybersecurity

- [ ] Configure and validate virtualization environment
- [ ] Configure virtual machine networking
- [ ] Develop cybersecurity lab environment
- [x] Configure Project Hermes as an independent workstation
- [x] Establish independent user environments
- [x] Verify simultaneous workstation operation
- [ ] Test user isolation and access controls
- [ ] Evaluate network segmentation
- [ ] Conduct hands-on cybersecurity labs
## Current Project Status

**Operational - Hardware Assembly and Initial System Configuration Complete**

All eight core hardware components have been received and installed. Project Athena has successfully completed initial POST, BIOS/UEFI configuration, Windows 11 installation, driver installation, and wireless network configuration.

Core hardware recognition has been verified using system monitoring tools.

Project Hermes has been deployed as an independent secondary workstation, replacing the original thin client architecture.

GitHub Desktop, Git, and Visual Studio Code have been installed and configured to support technical documentation and version control.

The next phase will focus on comprehensive hardware performance testing, virtualization, network configuration, cybersecurity lab development, and security validation.

## Status Key

- **Researching** - Component selection has not been finalized.
- **Selected** - Component chosen but not yet ordered.
- **Ordered** - Purchase completed; awaiting delivery.
- **Received** - Component physically received.
- **Installed** - Component physically installed in its designated system.
- **Tested** - Installation verified and component functionality tested.
- **Installed and Operational** - Workstation assembled or deployed, configured, and functioning independently.

---

*Project Athena will continue to be documented throughout assembly, configuration, testing, virtualization, and cybersecurity lab development.*
