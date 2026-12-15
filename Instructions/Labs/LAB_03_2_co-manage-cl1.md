---
title: 'Lab 3.2 – Co-manage CL1'
lab:
    title: 'Lab 3.2 – Co-manage CL1'
    module: 'Day 1 – Assess, bridge, connect'
---

# Lab 3.2 – Co-manage CL1

**Estimated time:** 25 minutes

**Goal:** Enroll CL1 into co-management and move the first workload to Intune for the pilot.

1. Cloud Attach properties → Enablement: automatic enrollment = Pilot, pilot collection Pilot-CoMgmt.
2. On CL1 as User1, check `dsregcmd /status`: `AzureAdPrt` must be YES (Lab 0.1). Open Edge once and confirm the single sign-on prompt. Then trigger Machine Policy Retrieval & Evaluation Cycle (Configuration Manager control panel → Actions).
3. Follow `CoManagementHandler.log` on CL1 until the MDM enrollment completes.
4. Cloud Attach properties → Workloads: move Compliance policies to **Pilot Intune**.
5. Cloud Attach properties → Staging: select the pilot collection Pilot-CoMgmt for Compliance policies. The Staging option only appears once a workload is set to Pilot Intune.

### Checkpoint

- [ ] CL1 shows Co-managed in Intune – a second CL1 entry "ConfigMgr" is expected until both records are merged
- [ ] CL2 stays ConfigMgr only
- [ ] Entra admin center → Devices: the MDM column of CL1 now names Configuration Manager, CL2 still shows None
- [ ] Compliance policies: Pilot Intune
- [ ] `CoManagementHandler.log` without errors
- [ ] Configuration Manager control panel → General → Co-management capabilities: CL1 = 8199 (8192 base + 4 Resource access + 2 Compliance policies + 1 co-management enabled), CL2 = 8197 (no Compliance bit: CL2 is not in Pilot-CoMgmt)

> **Note:** If enrollment does not start, check the MDM user scope, the license of User1 and the hybrid join state of CL1 (PRT). A user who has never confirmed the single sign-on prompt (shown in the EU) causes an error in the user MDM sync – opening the browser once after the hybrid join resolves it. A user who was already signed in while the device joined has no PRT (`AzureAdPrt` NO) until the next sign-in.

> **Note:** If `CoManagementHandler.log` shows `EnrollPending=1, UseRandomization=1` and `Queuing enrollment timer to fire at <date>`, the enrollment is queued, not broken. Configuration Manager randomizes the automatic enrollment ([How to enable co-management](https://learn.microsoft.com/intune/configmgr/comanage/how-to-enable)); in the lab the timer was set to the next day. `Could not check enrollment url` and `Device is not enrolled` in the same log only mean the device isn't enrolled yet. To enroll at once, start the enrollment with the device token as SYSTEM on CL1 (right-click Start → Terminal (Admin)). `deviceenroller.exe` is community knowledge, not documented on Learn; tested 2026-12-15 on a co-managed, hybrid joined trainer pod. Event 75 = enrolled, event 76 = failed with an error code.
>
> ```powershell
> $a = New-ScheduledTaskAction -Execute "$env:windir\System32\deviceenroller.exe" -Argument '/c /AutoEnrollMDMUsingAADDeviceCredential'
> Register-ScheduledTask -TaskName 'MdmEnrollNow' -Action $a -User 'SYSTEM' -RunLevel Highest -Force | Out-Null
> Start-ScheduledTask -TaskName 'MdmEnrollNow'
> Start-Sleep 30
> Get-WinEvent -LogName 'Microsoft-Windows-DeviceManagement-Enterprise-Diagnostic-Provider/Admin' -MaxEvents 10 |
>   Where-Object Id -in 75,76 | Select-Object TimeCreated, Id, Message
> Unregister-ScheduledTask -TaskName 'MdmEnrollNow' -Confirm:$false
> ```

> **Note:** After the two CL1 records merge, the ConfigMgr pages of CL1 disappear from the Intune admin center for about 12 to 18 hours. They are back the next morning (Lab 4.2).
