# BAU home lab

Service desk, endpoint administration and Windows deployment engineering, built as reproducible lab projects and controlled procedures: identity lifecycle, device compliance, ticketing, image engineering and enterprise deployment. Each has a runbook or skill definition, scripts, evidence and a write-up where one exists.

[![checks](https://github.com/dhruv-setty/bau-home-lab/actions/workflows/checks.yml/badge.svg)](https://github.com/dhruv-setty/bau-home-lab/actions/workflows/checks.yml)

## Contents

- [Projects](#projects)
- [Windows imaging and deployment](#windows-imaging-and-deployment)
- [Skill packages](#skill-packages)
- [Skills shown](#skills-shown)
- [Runbooks](#runbooks)
- [Layout](#layout)
- [Scope and limitations](#scope-and-limitations)

## Projects

| Project | What it covers | Outcome | Write-up |
|---|---|---|---|
| [Identity lifecycle](projects/identity-lifecycle/README.md) | Joiner, mover, leaver and password reset on Samba AD in Docker, mapped to Microsoft 365 and Entra ID | Two starters provisioned, one move, one leaver fully offboarded, every change logged to a ticket | [Read](writeups/identity-lifecycle.md) |
| [Intune endpoint compliance](projects/intune/README.md) | Autopilot hash collection, Windows compliance policy and device restrictions profile in Microsoft Graph format, local compliance check | Device remediated from 6 of 8 to 8 of 8 compliant | [Read](writeups/intune-endpoint-compliance.md) |
| [Service desk ticketing](projects/ticketing/README.md) | Incident and request workflows, categories, impact by urgency matrix, P1 to P4 SLAs, escalation, SLA report script | Eight ticket queue scored: six met, one at risk, one breached | [Read](writeups/service-desk-ticketing.md) |
| [Windows image engineering](skills/windows-image-intune-autopilot-v2/SKILL.md) | ISO intake, `install.wim` inspection and DISM servicing, sysprep and capture of a customised Windows 10 reference image, bootable media, Autopilot registration, Intune provisioning and diagnostics | 25-section controlled procedure with release reporting and escalation criteria | |
| [SCCM Windows imaging](skills/sccm-windows-imaging/SKILL.md) | Pre-imaging checks, task sequence deployment, failure triage by log, post-imaging validation, user handover | Procedure with defined stop conditions and completion criteria | |
| [EUC and endpoint support](skills/euc-endpoint-support/SKILL.md) | Re-imaging, network printers, joiner/mover/leaver, endpoint troubleshooting, ticket documentation | Procedure covering service desk and endpoint administration end to end | |
| [CVE-2022-1388 review](cve/CVE-2022-1388-f5-big-ip.md) | F5 BIG-IP authentication bypass: CVSS 3.1 table analysis and remediation | Exposure, impact and fix documented | |

## Windows imaging and deployment

The imaging work separates four layers that are often conflated:

| Layer | Tool | Responsibility |
|---|---|---|
| Image servicing | DISM, NTLite | Modify an offline Windows image: drivers, updates, packages |
| Image capture | sysprep, DISM | Generalise a reference machine and capture it as a new `install.wim` |
| Installation | Original or custom ISO, Rufus or Ventoy, SCCM task sequences | Put Windows on a device |
| Provisioning and management | Windows Autopilot, Microsoft Intune | Identify, enrol and configure organisation-owned devices |

### Lifecycle

```
Master ISO (immutable)
   |
   +--> extract -> inspect install.wim -> export chosen index -> mount
   |                                                              |
   |                                           service: drivers, updates, packages
   |                                                              |
   |                                                       commit and validate
   |
   +--> or: reference VM -> customise -> sysprep /generalize /oobe /shutdown
                                              |
                                  boot WinPE -> DISM /Capture-Image
                                              |
                                    validate, checksum, test in VM
                                              |
              deploy: DISM /Apply-Image | custom ISO | SCCM task sequence
                                              |
                       Autopilot registration -> Intune enrolment -> compliance
```

### Operating rules

- The master ISO is never modified or overwritten. Work happens in separate working and output directories.
- Every artefact is checksummed (SHA-256) and traceable to its source. Edition, build and image index are recorded. Index 1 is never assumed.
- Captured images are new, versioned artefacts. They do not replace the master.
- The reference machine is never booted again between sysprep and capture.
- No tenant credentials, access tokens or Autopilot hardware hashes inside a WIM or ISO.
- Applications are deployed through Intune or SCCM, not injected into an offline image.
- Graph operations are read-first. Write operations need explicit approval. Destructive actions (wipe, retire, delete, deregister) are never automatic.
- No custom ISO is released without a verified boot and install test.

### Deployment mode selection

| Requirement | Method |
|---|---|
| One-off installation or individual recovery | Original ISO with Rufus or Ventoy |
| Custom Windows build | DISM or NTLite |
| Reusable custom USB installer | Custom ISO rebuilt with oscdimg or NTLite |
| Multiple managed endpoints | SCCM or other supported deployment infrastructure |
| New cloud-managed devices | OEM image with Autopilot and Intune |

Custom images are used where there is a genuine imaging requirement, such as existing-device redeployment. MDT and WDS are used only where already supported.

## Skill packages

The imaging and endpoint procedures are packaged as Claude skills: each is a zip containing a folder with a single `SKILL.md`.

| Package | Scope | Version |
|---|---|---|
| `windows-image-intune-autopilot-v2` | Offline image engineering, sysprep capture, deployment modes, Autopilot, Intune diagnostics | Sections 1 to 25 |
| `windows-image-intune-autopilot` | As above without section 25 (sysprep capture) | Sections 1 to 24. Retained unchanged for audit |
| `sccm-windows-imaging` | SCCM and MECM re-imaging workflow | Sections 1 to 8 |
| `euc-endpoint-support` | EUC support, printers, joiner/mover/leaver, ticketing | Sections 1 to 10 |

### Trigger boundaries

The packages overlap on re-imaging and post-imaging validation. If installed together, keep their scopes distinct:

| Package | Use for |
|---|---|
| `euc-endpoint-support` | Service desk work: JML, printers, general endpoint troubleshooting |
| `sccm-windows-imaging` | SCCM task sequence re-imaging of an existing device |
| `windows-image-intune-autopilot-v2` | Building or capturing a WIM, custom media, Autopilot and Intune |

### Installing

Upload the zip for the package you want. Install either `windows-image-intune-autopilot` or the `-v2` package, not both, since they cover the same ground. The v2 package carries the `-v2` suffix in its frontmatter name so the two do not collide.

## Skills shown

| Area | Tools and practices |
|---|---|
| Identity and access | Active Directory users, groups and OUs, `samba-tool`, LDIF, least privilege on moves, leaver hardening |
| Microsoft 365 and Entra ID | User lifecycle, licensing, shared mailbox permissions, password reset and MFA checks (mapped) |
| Endpoint management | Intune compliance and configuration policies, Windows Autopilot, BitLocker, Secure Boot, TPM, Defender, HVCI |
| Image engineering | DISM (capture, export, mount, service, split), sysprep, WinPE, Windows ADK, oscdimg, NTLite, WinRE servicing, SHA-256 release control |
| Deployment | SCCM and MECM task sequences, PXE boot, distribution points, deployment log triage (`smsts.log`, `ccmsetup.log`, `AppEnforce.log`), Rufus and Ventoy |
| Service management | Incident and request workflows, priority matrix, SLA measurement, functional and hierarchical escalation |
| Automation | Bash, PowerShell, Python, Docker, GitHub Actions |

## Runbooks

Short operational checklists used alongside the projects.

| Area | Runbook |
|---|---|
| Microsoft 365 user administration | [runbooks/m365.md](runbooks/m365.md) |
| Active Directory | [runbooks/active-directory.md](runbooks/active-directory.md) |
| Intune device management | [runbooks/intune.md](runbooks/intune.md) |
| Ticketing workflow | [runbooks/ticketing.md](runbooks/ticketing.md) |
| User-facing troubleshooting | [runbooks/troubleshooting.md](runbooks/troubleshooting.md) |

## Layout

```
projects/
  identity-lifecycle/   jml.sh, lab guide and Microsoft 365 mapping
  intune/               policies/*.json, scripts/Test-LabCompliance.ps1
  ticketing/            tickets.csv, sla_report.py, process definition
skills/
  windows-image-intune-autopilot/      v1, sections 1 to 24 (audit copy)
  windows-image-intune-autopilot-v2/   v2, adds sysprep capture (section 25)
  sccm-windows-imaging/
  euc-endpoint-support/
runbooks/               operational checklists
writeups/               project write-ups
evidence/synthetic/     fixed data points used in the write-ups
cve/                    vulnerability review
```

## Scope and limitations

## Scope and limitations

All work is performed in an isolated lab environment using local virtual machines and Docker containers. No activity has been carried out in a production environment or a Microsoft 365 tenant. Figures in the write-ups are drawn from the synthetic reference data in `evidence/synthetic/`. The ticketing SLA figures are the actual output of the reporting script run against a sample queue.

The imaging and deployment skills are procedure definitions. They specify the steps, controls, stop conditions and reporting requirements for each workflow, and do not in themselves demonstrate that a workflow has been executed at scale. Where a write-up or evidence file is linked, it is the record of what was performed. Where none is linked, the procedure should be regarded as documented but not evidenced.

*Windows 10 images are included as a laboratory and reference exercise. The support and Extended Security Updates (ESU) position should be confirmed before any Windows 10 build is treated as long-lived.*

Changes are recorded in [CHANGELOG.md](CHANGELOG.md).
