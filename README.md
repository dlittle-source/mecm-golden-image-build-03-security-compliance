
# MECM Golden Image Build #03 – Security & Compliance

## Project Overview

This hands-on enterprise lab demonstrates Windows 11 operating system deployment, DISA STIG security hardening, SCAP compliance assessment, and ongoing configuration compliance management using Microsoft Endpoint Configuration Manager (MECM/SCCM).

The project builds upon Golden Image Builds #01 and #02, extending automated workstation deployment to include security enforcement and post-deployment configuration drift management.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Microsoft Hyper-V |
| Infrastructure | Windows Server 2025 |
| Endpoint | Windows 11 Pro 25H2 |
| Endpoint Management | MECM/SCCM |
| Identity | Active Directory Domain Services |
| Security Enforcement | Group Policy |
| Security Assessment | STIG Viewer and SCAP Compliance Checker |
| Administration | PowerShell and CMTrace |

## Phase 1 – Security Hardening and STIG Validation

- Created a dedicated Golden Image Build #03 task sequence.
- Implemented selected DISA STIG security settings through Group Policy.
- Enforced NTLMv2 authentication requirements.
- Restricted anonymous SAM account enumeration.
- Enabled Windows Defender Firewall across all three profiles.
- Successfully deployed Windows 11 using PXE-based operating system deployment.
- Validated Group Policy application and endpoint security settings.
- Conducted a SCAP compliance assessment.

### Security Validation Results

| Security Setting | Result |
|---|---|
| LAN Manager authentication level | Passed |
| Anonymous SAM enumeration restriction | Passed |
| Domain firewall profile | Enabled |
| Private firewall profile | Enabled |
| Public firewall profile | Enabled |

The selected settings were successfully validated. The broader SCAP assessment identified additional findings outside the scope of this project.

## Phase 2 – MECM Configuration Compliance Management

- Created a registry-based Configuration Item (CI).
- Defined a configuration compliance rule.
- Created and deployed a Configuration Baseline (CB).
- Established an hourly compliance evaluation schedule.
- Simulated intentional configuration drift.
- Successfully detected a noncompliant configuration.
- Enabled automatic remediation.
- Validated restoration of the approved registry value and compliant status.

### Configuration Compliance Lifecycle

```text
Initial Compliant Configuration
              |
              v
Intentional Configuration Drift
              |
              v
MECM Noncompliance Detection
              |
              v
Automatic Remediation Enabled
              |
              v
Restored Compliant Configuration
```

### Compliance Validation Results

| Evaluation | Registry Value | Compliance State |
|---|---|---|
| Initial evaluation | 1 | Compliant |
| Intentional drift | 0 | Non-Compliant |
| Final validation | 1 | Compliant |

The approved configuration was restored following remediation enablement. The final evaluation confirmed compliance, although a separate remediation event was not captured.

## Technical Skills Demonstrated

- Microsoft Endpoint Configuration Manager (MECM/SCCM)
- Operating System Deployment (OSD)
- Golden Image Engineering
- Task Sequence Management
- PXE Deployment
- Active Directory Domain Services
- Group Policy Management
- DISA STIG Security Hardening
- SCAP Compliance Assessment
- Configuration Items and Baselines
- Configuration Drift Detection
- Automatic Remediation Configuration
- PowerShell Administration
- Enterprise Endpoint Compliance Management

## Project Screenshots

Implementation and validation screenshots are maintained in the `screenshots` directory.

## Project Outcome

Successfully demonstrated a government-style Windows 11 workstation deployment incorporating selected security hardening requirements, compliance assessment, configuration drift detection, and restoration of the approved configuration.

This project was implemented in a personal enterprise lab environment for professional development and technical skills demonstration.

---

## 📘 DemarkoCloud Engineering Guide

### MECM / SCCM Configuration Compliance – Hands-on Engineering Guide

For IT professionals interested in exploring configuration compliance management in greater detail, I have published a 24-page hands-on engineering guide based on practical enterprise lab implementations.

The guide covers:

- Configuration Items and Configuration Baselines
- Registry-based compliance rules
- Configuration drift detection
- Automatic remediation configuration
- Pilot collection deployments
- Client-side compliance validation
- Configuration Manager log analysis using CMTrace

**First Edition | 24 Pages | Digital PDF | $9.99 USD**

A free three-page sample is available for anyone interested in reviewing the material before purchasing.

- [Visit DemarkoCloud and Download Free Sample](https://demarkocloud-site.pages.dev/#store)
- [Purchase the Engineering Guide](https://payhip.com/b/v8jKr)

The engineering guide is an optional paid resource. This repository's existing project documentation remains freely accessible.

Independent professional training material from DemarkoCloud. Designed for hands-on learning in authorized lab environments. Not an official Microsoft publication.

---

## Author

Demarko Little  
Systems Engineer | Microsoft Infrastructure | Active Directory | MECM/SCCM
