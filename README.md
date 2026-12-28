# MECM Golden Image Build #04 – OSD Troubleshooting and Recovery

## Project Overview

This project demonstrates enterprise-level Windows 11 Operating System Deployment (OSD) troubleshooting and recovery using Microsoft Configuration Manager (MECM/SCCM).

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
| Lab Domain | corp.example.com |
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

Windows 11 - Golden Image Build 04 - OSD Recovery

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

WIN-OSD02 - Build 04 - Pre-Failure Baseline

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

The intentional failure step was positioned after corporate branding and before application deployment to demonstrate how a failed action can prevent subsequent task sequence operations.

The modified task sequence was deployed to WIN-OSD02 on December 24, 2026.

The deployment failed as expected.

### Controlled Failure Evidence

![OSD Task Sequence Failure](screenshots/05-OSD-Task-Sequence-Failure.webp)

*Figure 1 — Controlled OSD task sequence failure on WIN-OSD02.*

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
| `0x00000001` | Intentional command returned exit code 1 |
| `0x80004004` | Task sequence group execution aborted |
| `0x80004005` | Final task sequence failure |

### Root Cause

The Run Command Line step returned an exit code of 1, which was not included in the configured success codes.

Because Continue on error was disabled, the task sequence terminated and prevented subsequent application deployment operations from being reached.

The failure was isolated to the intentionally introduced task sequence action rather than an operating system installation failure.

### Failure Evidence

The following task sequence environment variables confirmed the failed action:

- `_SMSTSLastActionName=Simulate OSD Failure`
- `_SMSTSLastActionRetCode=1`
- `_SMSTSLastActionSucceeded=false`

![SMSTS Failure Evidence](screenshots/06-OSD-SMSTS-Failure-Evidence.webp)

*Figure 2 — SMSTS.log entries documenting the task sequence failure.*

![Root Cause Investigation](screenshots/07-OSD-Root-Cause-Investigation.webp)

*Figure 3 — CMTrace investigation identifying the failed action and associated return codes.*

**Supporting log:** [Sanitized OSD Failure Log](logs/Build04-OSD-Failure-smsts-sanitized.log)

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

- Successful completion of the Setup Operating System group.
- Successful Corporate Applications installation.
- Finance Applications group skipped because it was disabled.
- IT Applications group skipped because its deployment condition evaluated to false.
- Successful completion of the Application Deployment group.
- Successful task sequence completion.
- Operational CCMExec service.
- Successful Management Point connectivity.
- Successful exit from client provisioning mode.
- Successful log finalization.

The application group skips were not task sequence failures. Cleanup-related errors were also recorded, but they did not prevent the deployment from reporting a successful final result. Individual skipped application installations were not demonstrated by this run.

**Final Task Sequence Result:**

`Task sequence completed 0x00000000`

**Completion Time:** 4:45:47 PM

![OSD Recovery Success](screenshots/08-OSD-Recovery-Success.webp)

*Figure 4 — Recovered Windows 11 workstation and SMSTS.log evidence following the successful deployment.*

**Supporting log:** [Sanitized OSD Recovery Log](logs/Build04-OSD-Recovery-smsts-sanitized.log)

### Failure and Recovery Comparison

| Validation | Failed Deployment | Recovery Deployment |
|---|---|---|
| Deployment Date | December 24, 2026 | December 25, 2026 |
| Task Sequence Status | Failed | Successful |
| Intentional Failure Step | Present | Removed |
| Corporate Applications | Not reached | Successful |
| Finance Applications | Not reached | Skipped – disabled |
| IT Applications | Not reached | Skipped – condition evaluated false |
| Application Deployment Group | Not reached | Successful |
| Final Return Code | `0x80004005` | `0x00000000` |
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
| Finance Applications | Skipped – group disabled |
| IT Applications | Skipped – deployment condition evaluated false |
| Group Policy Application | Passed |
| Security Configuration | Passed |
| Configuration Compliance | Passed |
| Corporate Desktop Branding | Passed |
| Task Sequence Completion | Passed |

Final workstation validation was completed successfully for the intended pilot deployment. The application group results reflect the actual task sequence execution recorded in SMSTS.log.

**Incident Status: Resolved**

---

## Engineering Workflow

Baseline Deployment → Recovery Checkpoint → Controlled Failure → Log Investigation → Root Cause Analysis → Corrective Action → Recovery Deployment → Post-Recovery Validation

---

## Sanitized Diagnostic Logs

The following public-safe log excerpts preserve the key deployment events, return codes, timestamps, and troubleshooting evidence.

| Log File | Purpose |
|---|---|
| [OSD Failure Log](logs/Build04-OSD-Failure-smsts-sanitized.log) | Documents the intentional failure, root cause, group execution abort, and final failure result. |
| [OSD Recovery Log](logs/Build04-OSD-Recovery-smsts-sanitized.log) | Documents corrective deployment results, application group outcomes, and successful task sequence completion. |

The published files contain selected original diagnostic entries with infrastructure identifiers redacted and unrelated or sensitive entries omitted. They are not complete diagnostic logs. The original logs are retained privately for technical reference.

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

A successful Windows logon does not necessarily mean that the entire OSD task sequence completed successfully. The final task sequence result and the status of individual deployment actions must be reviewed independently.

Similarly, application groups that are intentionally disabled or skipped because their conditions evaluate to false should not be recorded as successful installations.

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

**Portfolio:** https://demarkocloud-site.pages.dev/

**GitHub:** https://github.com/dlittle-source

**LinkedIn:** https://www.linkedin.com/in/demarkol/

---

*This project was conducted in a controlled personal enterprise lab environment for technical development and professional portfolio demonstration.*
