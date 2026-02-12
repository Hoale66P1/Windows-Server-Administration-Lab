# Enterprise Windows Server Administration & Active Directory Lab

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D4?logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-Domain_Services-0078D4)
![VMware](https://img.shields.io/badge/Virtualization-VMware_Workstation-607078?logo=vmware&logoColor=white)
![Security](https://img.shields.io/badge/Security-Hardened-green)

A production-simulated corporate network environment demonstrating enterprise-level **System Administration**, **Identity & Access Management (IAM)**, and **Infrastructure Security** using Windows Server 2022 and Active Directory Domain Services.

---

## Project Overview

This project replicates a real-world enterprise IT infrastructure, showcasing hands-on expertise in:

* **Domain Controller Administration** - Deployed and configured Windows Server 2022 as the primary Domain Controller (DC01) for the `lab.local` domain
* **Active Directory Management** - Designed hierarchical Organizational Unit (OU) structure and managed user lifecycle operations
* **Group Policy Enforcement** - Implemented centralized security policies and automated system configurations across domain-joined devices
* **Access Control & Security Hardening** - Enforced role-based permissions using NTFS and configured security monitoring systems
* **Business Continuity** - Established automated backup strategies with disaster recovery capabilities

**Use Case:** This lab environment simulates IT operations for a multi-department organization, demonstrating skills essential for a **System Administrator Intern** role.

---

## Network Topology

```
┌─────────────────────────────────────────────────────────┐
│              VMware Workstation Pro (Host)              │
│                                                         │
│  ┌──────────────────────┐      ┌──────────────────┐   │
│  │   Windows Server 2022 │      │  Windows 10 Ent  │   │
│  │   ────────────────    │      │  ──────────────  │   │
│  │   Role: DC01          │◄────►│  Domain Member   │   │
│  │   Domain Controller   │      │  Hostname: PC01  │   │
│  │   IP: 192.168.X.10    │      │  IP: DHCP        │   │
│  │   DNS: Self           │      │  Domain: lab.local│  │
│  └──────────────────────┘      └──────────────────┘   │
│           │                              │              │
│           └──────────────────────────────┘              │
│                  NAT Network                            │
└─────────────────────────────────────────────────────────┘
```

---

## Key Implementations

### Infrastructure & Virtualization

**Deployed VMware Workstation Pro** as the hypervisor platform for isolated lab environment

**Provisioned Windows Server 2022** with Domain Controller role installation and configuration

**Configured NAT Networking** with static IP assignment for server stability and DNS resolver setup

**Domain-joined Windows 10 Enterprise** client to the `lab.local` Active Directory domain

### Identity & Access Management (IAM)

**Installed Active Directory Domain Services (AD DS)** and promoted server to Domain Controller

**Designed Organizational Units (OUs):**
   * `IT-Department` - Technical staff with elevated privileges
   * `HR-Department` - Human resources personnel with restricted access

**Created domain user accounts** with department-specific group memberships (e.g., `hoa.le@lab.local`)

**Assigned granular permissions** based on business roles and least privilege principle

### Group Policy Objects (GPO) & Centralized Management

**Enforced security hardening policies:**
   * Blocked access to C: Drive to prevent unauthorized system modifications
   * Restricted access to Control Panel and system utilities

**Automated drive mapping:**
   * Configured automatic Z: drive mapping to department shared folders via logon scripts

**Implemented password complexity requirements:**
   * Minimum 8 characters with complexity enforcement
   * Account lockout policy after failed login attempts

**Applied GPO inheritance** across Organizational Units for policy propagation

### File Server & Storage Management

**Configured shared folders** for departmental data storage:
   * `\\DC01\IT-Share` - IT Department resources
   * `\\DC01\HR-Share` - HR Department documents

**Enforced NTFS permissions** with role-based access control:
   * IT Department: Read/Write access to IT-Share
   * HR Department: Read-only access to HR-Share
   * Cross-department isolation to prevent data leakage

**Mapped network drives** automatically via Group Policy for seamless user experience

### Backup & Disaster Recovery

**Deployed Windows Server Backup** for data protection and business continuity

**Scheduled automated daily backups:**
   * Full system state backup
   * Bare Metal Recovery (BMR) backup for complete system restoration

**Configured backup retention policy** to maintain 7-day recovery window

**Tested recovery procedures** to validate backup integrity and restoration capabilities

### Security Monitoring & Auditing

**Enabled advanced auditing** via Group Policy:
   * Account logon/logoff events
   * Failed authentication attempts
   * Privileged user activity

**Monitored Event Viewer Security Logs** for suspicious activities:
   * Event ID 4625 (Failed login attempts)
   * Event ID 4740 (Account lockout events)

**Configured log retention** for compliance and forensic investigation

---

## Security & Hardening

This lab implements defense-in-depth security strategies:

| Security Control | Implementation | Purpose |
|---|---|---|
| **Domain Isolation** | Active Directory domain boundaries | Network segmentation and access control |
| **Least Privilege** | NTFS permissions + AD groups | Minimize blast radius of compromised accounts |
| **System Protection** | GPO blocking C: drive access | Prevent malware execution and unauthorized changes |
| **Password Enforcement** | Complexity policies via GPO | Reduce credential-based attacks |
| **Audit Logging** | Security event monitoring | Detect and investigate security incidents |
| **Backup Strategy** | Automated daily backups | Ensure business continuity and disaster recovery |
| **Network Security** | NAT isolation + DNS control | Contain lateral movement in simulated breaches |

---

## Lab Evidence & Screenshots

### Active Directory Configuration
*Organizational Unit structure with IT and HR departments*

### Group Policy Implementation
*Security policies blocking C: drive and enforcing password complexity*

### Shared Folder Access Control
*Role-based access control for departmental data*

### Backup & Recovery
*Scheduled backup configuration with bare metal recovery*

### Security Monitoring
*Event Viewer showing audited failed authentication attempts*

---

## Technical Skills Demonstrated

* **Windows Server Administration** - Domain Controller deployment, role configuration, system management
* **Active Directory Services** - OU design, user/group management, domain operations
* **Group Policy Management** - Security hardening, automation, centralized configuration
* **Identity & Access Management** - RBAC implementation, permission auditing, least privilege
* **Storage & File Services** - Share configuration, NTFS permissions, network drive mapping
* **Backup & Recovery** - Disaster recovery planning, automated backup, BMR testing
* **Security Operations** - Event log analysis, audit policy configuration, threat detection
* **Virtualization** - VMware Workstation management, network configuration, resource allocation

---

## Lab Environment Specifications

| Component | Configuration |
|---|---|
| **Hypervisor** | VMware Workstation Pro 17.x |
| **Server OS** | Windows Server 2022 Standard |
| **Client OS** | Windows 10 Enterprise |
| **Domain** | lab.local |
| **Domain Controller** | DC01 (192.168.X.10) |
| **AD Functional Level** | Windows Server 2016 |
| **Network Mode** | NAT (Private Network) |
| **DNS** | Hosted on DC01 |
| **Backup Target** | External storage volume |

---

## Learning Outcomes

This hands-on lab project provided practical experience in:

1. **Enterprise Infrastructure Design** - Planning and implementing scalable Active Directory architecture
2. **Security-First Operations** - Applying industry best practices for access control and hardening
3. **Automation & Efficiency** - Reducing administrative overhead with Group Policy and scripting
4. **Troubleshooting & Diagnostics** - Using Event Viewer and logs to identify and resolve issues
5. **Business Continuity Planning** - Understanding backup strategies critical for production environments

---

## Notes

* This is a **lab environment** designed for learning and skill demonstration purposes
* Security configurations follow Microsoft best practices and CIS Benchmarks
* All credentials and network configurations are isolated within VMware NAT network
* Future enhancements may include PowerShell automation, DHCP/WSUS services, and multi-site AD replication

---

## Author

**Hoa Le**
* GitHub: https://github.com/Hoale66P1
* Position Target: System Administrator Intern
* Focus Areas: Windows Server | Active Directory | Infrastructure Security

---

## License

This project is for educational and demonstration purposes.
