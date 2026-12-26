# MECM Golden Image Build #04 – OSD Troubleshooting and Recovery

## Project Overview

This project demonstrates enterprise-level Windows 11 Operating System Deployment (OSD) troubleshooting and recovery using Microsoft Endpoint Configuration Manager (MECM).

The objective was to intentionally introduce a task sequence failure, investigate the incident using CMTrace and SMSTS.log, identify the root cause, implement corrective action, and successfully recover the affected workstation.

This project builds upon Golden Image Build #03 – Government Standard, preserving its existing security, application deployment, and configuration compliance settings.

**Project Status:** Completed  
**Completion Date:** December 25, 2026  
**Engineer:** Demarko Little  
**Organization:** DemarkoCloud

---

## Technical Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | Microsoft Hyper-V |
| Operating System | Windows 11 |
| Deployment Platform | Microsoft Configuration Manager |
| Directory Services | Active Directory Domain Services |
| Domain | corp.example.com |
| Management Point | WIN-CM01 |
| Test Workstation | WIN-OSD02 |
| Device Collection | Corporate – OSD Pilot |
| Troubleshooting Tool | CMTrace |
| Primary Log | SMSTS.log |

## Project Objectives

- Establish a successful OSD deployment baseline.
- Preserve the original production-style task sequence.
- Create a Hyper-V recovery checkpoint.
- Introduce a controlled task sequence failure.
- Investigate the failure using SMSTS.log.
- Perform root cause analysis.
- Implement corrective action.
- Execute a successful recovery deployment.
- Validate enterprise workstation functionality.
- Document failure and recovery evidence.

---

## Phase 1 – Baseline Deployment

Golden Image Build #03 was duplicated to create a dedicated troubleshooting and recovery task sequence.

**Task Sequence Name:**

Windows 11 – Golden Image Build 04 – OSD Recovery

The initial deployment was successfully executed against WIN-OSD02.

Post-deployment validation confirmed:

- Active Directory domain membership.
- Correct organizational unit placement.
- MECM client functionality.
- Corporate desktop branding.
- Security and configuration compliance.
- Successful operating system deployment.

A Hyper-V checkpoint was created following successful baseline validation.

**Checkpoint Name:**

WIN-OSD02 – Build 04 – Pre-Failure Baseline

---

## Phase 2 – Controlled OSD Failure

A Run Command Line step was introduced into the Build #04 task sequence.

**Step Name:** Simulate OSD Failure

**Command:**

`cmd.exe /c exit 1`

**Configuration:**

- Step enabled.
- Success codes: 0 and 3010.
- Continue on error: Disabled.
- Parent group: Setup Operating System.

The intentional failure step was positioned before application deployment to demonstrate how a failed action can prevent subsequent task sequence operations.

The modified task sequence was deployed to WIN-OSD02 on December 24, 2026.

The deployment failed as expected.

---

## Phase 3 – Incident Investigation

**Incident ID:** INC-OSD-004

**Affected Workstation:** WIN-OSD02

**Incident Date:** December 24, 2026

The failed deployment was investigated using the Configuration Manager Trace Log Tool (CMTrace).

**Log Location:**

`C:\Windows\CCM\Logs\smsts.log`

The original failure log was preserved before implementing corrective action.

### Error Code Analysis

| Error Code | Description |
|---|---|
| 0x00000001 | Intentional command returned exit code 1 |
| 0x80004004 | Task sequence group execution aborted |
| 0x80004005 | Final task sequence failure |

### Root Cause

The Run Command Line step returned an exit code of 1, which was not included in the configured success codes.

Because Continue on error was disabled, the task sequence terminated and prevented subsequent application deployment operations.

The failure was isolated to the intentionally introduced task sequence action rather than an operating system installation failure.

### Failure Evidence

The following task sequence environment variables confirmed the failed action:

- `_SMSTSLastActionName=Simulate OSD Failure`
- `_SMSTSLastActionRetCode=1`
- `_SMSTSLastActionSucceeded=false`

---

## Phase 4 – Corrective Action

The following corrective actions were implemented:

1. Removed the Simulate OSD Failure step from Build #04.
2. Preserved the original Build #03 task sequence.
3. Restored WIN-OSD02 to its last known-good Hyper-V checkpoint.
4. Verified the corrected task sequence configuration.
5. Confirmed the deployment collection and intended test workstation.
6. Verified deployment rerun behavior.
7. Initiated the recovery deployment.

The original failure evidence was retained for comparison.

---

## Phase 5 – Successful Recovery Deployment

The corrected task sequence was successfully executed on December 25, 2026.

The recovery SMSTS.log confirmed:

- Successful Corporate Applications installation.
- Successful task sequence completion.
- Operational CCMExec service.
- Successful Management Point connectivity.
- Successful exit from client provisioning mode.
- Successful log finalization.

**Final Task Sequence Result:**

`Task sequence completed 0x00000000`

**Completion Time:** 4:45:47 PM

### Failure and Recovery Comparison

| Validation | Failed Deployment | Recovery Deployment |
|---|---|---|
| Deployment Date | December 24, 2026 | December 25, 2026 |
| Task Sequence Status | Failed | Successful |
| Intentional Failure Step | Present | Removed |
| Corporate Applications | Not reached | Successful |
| Final Return Code | 0x80004005 | 0x00000000 |
| Recovery Required | Yes | Resolved |

---

## Phase 6 – Post-Recovery Validation

| Validation Component | Result |
|---|---|
| Windows 11 Operating System | Passed |
| Active Directory Domain Membership | Passed |
| Organizational Unit Placement | Passed |
| MECM Client Functionality | Passed |
| Corporate Applications | Passed |
| IT Applications | Passed |
| Group Policy Application | Passed |
| Security Configuration | Passed |
| Configuration Compliance | Passed |
| Corporate Desktop Branding | Passed |
| Task Sequence Completion | Passed |

Final workstation validation was completed successfully.

**Incident Status: Resolved**

---

## Engineering Workflow

Baseline Deployment → Recovery Checkpoint → Controlled Failure → Log Investigation → Root Cause Analysis → Corrective Action → Recovery Deployment → Post-Recovery Validation

---

## Skills Demonstrated

- Microsoft Configuration Manager administration.
- Windows 11 operating system deployment.
- Task sequence engineering.
- OSD failure investigation.
- CMTrace log analysis.
- SMSTS.log troubleshooting.
- Error code interpretation.
- Root cause analysis.
- Hyper-V checkpoint recovery.
- Application deployment validation.
- Active Directory integration.
- Group Policy validation.
- Security and configuration compliance.
- Incident documentation and recovery procedures.

---

## Lessons Learned

This project demonstrated the importance of establishing a known-good deployment baseline before introducing configuration changes.

The investigation also reinforced the importance of identifying the original failed action rather than relying exclusively on the final task sequence error code.

Preserving failure logs before recovery provides valuable evidence for root cause analysis, incident documentation, and comparison against successful deployments.

---

## MECM Master Training Series

- Build #01 – Golden Image and Operating System Deployment
- Build #02 – Enterprise OSD Deployment
- Build #03 – Government Standard: Security and Configuration Compliance
- Build #04 – OSD Troubleshooting and Recovery
- Build #05 – USB-Based and Offline OSD (Upcoming)

---

## About the Engineer

Demarko Little is a Microsoft Systems Engineer with over 20 years of experience supporting federal government IT environments.

Technical areas of focus include Windows Server, Active Directory, Microsoft Configuration Manager, enterprise endpoint management, hybrid identity, security compliance, and infrastructure troubleshooting.

**Portfolio:** https://demarkocloud.com

**GitHub:** https://github.com/dlittle-source

**LinkedIn:** https://www.linkedin.com/in/demarkol/

---

*This project was conducted in a controlled personal enterprise lab environment for technical development and professional portfolio demonstration.*
