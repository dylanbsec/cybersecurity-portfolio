# IT Support Troubleshooting Log

This log documents technical issues encountered during my professional IT support experience, including the troubleshooting methods used, resolutions achieved, and lessons learned.

All entries are anonymised to protect organisational and user confidentiality.

---

## Entry 001 - USB-C External Monitor Connection Failure

**Date:** 11 November 2026

**Category:** Windows / Hardware / Device Drivers

**Status:** Resolved

### Issue

A user's Windows laptop stopped displaying output to external monitors through its USB-C connection, despite having worked earlier that day.

### Troubleshooting Steps

1. Tested the laptop with multiple external monitors to rule out an individual monitor fault.
2. Used `Win + P` to check Windows display projection settings.
3. Investigated potential driver issues and performed several driver updates.
4. Performed a full shutdown and restarted the laptop.
5. Reconnected the USB-C cable and tested external display functionality.

### Resolution

External monitor connectivity was successfully restored following driver updates and a full system restart.

Although the exact cause was not conclusively identified, the issue may have involved outdated drivers or a temporary USB-C device initialisation problem.

### Reflection

This issue reinforced the importance of systematic troubleshooting and eliminating potential causes before reaching a conclusion.

Testing multiple monitors helped narrow the investigation towards the laptop itself, while driver updates and a full shutdown ultimately restored functionality.

I also recognised the importance of distinguishing between a successful resolution and a confirmed root cause. Although the problem was fixed, I cannot definitively attribute it to one particular action.

### Key Takeaways

- Test alternative hardware to isolate potential faults.
- Check Windows display settings before investigating more complex causes.
- Consider driver compatibility and updates when troubleshooting peripheral connections.
- A full shutdown can help resolve temporary device or driver issues.
- Document both the resolution and any uncertainty surrounding the root cause.

---

## Entry 002 - Windows Battery & Power Management Troubleshooting


**Date:** 18 November 2026

**Category:** Windows / Power Management / System Performance

**Status:** Resolved

### Issue

Investigated excessive laptop battery drain to determine whether battery degradation, background processes or power management issues were contributing factors.

### Diagnostic Commands
- powercfg /batteryreport - Assesses battery health, capacity and usage history.
- powercfg /sleepstudy - Analyses Modern Standby behaviour and power consumption.
- powercfg /energy - Identifies energy efficiency and power management issues.
- powercfg /energy /duration 120 - Performs an extended energy analysis.
- powercfg /requests - Identifies processes preventing automatic sleep or display power-off.
- powercfg /lastwake - Identifies the most recent system wake event.
- powercfg.cpl - Opens Windows Power Options.

### Troubleshooting Steps

1. Assessed battery health by comparing design capacity against full charge capacity.
2. Investigated historical battery usage, standby behaviour and power requests.
3. Reviewed power management settings and background process utilisation.
4. Installed outstanding Windows and driver updates.
5. Repeated energy diagnostics to assess improvements.
   
### Reflection

This investigation developed my understanding of Windows power management and the diagnostic capabilities of powercfg.

I learned that excessive battery drain does not necessarily indicate a defective battery, and that background processes, drivers and standby behaviour can contribute to power consumption.

It also reinforced the importance of interpreting diagnostic warnings within context, rather than treating every reported issue as a fault. Repeating diagnostics after implementing changes allowed me to assess their effectiveness without assuming the underlying issue had been resolved.

### Key Takeaways
- Battery health and battery consumption are separate considerations.
- Screen-off and sleep are different power states.
- Essential system processes can contribute to excessive power consumption.

---

## Entry 003 - Windows Wi-Fi Driver Troubleshooting

**Date:** 7 December 2026

**Category:** Windows / Networking / Device Drivers

**Status:** Resolved

### Issue
Investigated a Windows computer that suddenly stopped detecting wireless networks following a shutdown and subsequent boot, despite the wireless adapter being recognised by the operating system.

### Diagnostic Commands & Tools
- `ipconfig /all` - Examines network adapter configuration.
- `netsh wlan show interfaces` - Displays wireless interface and radio status.
- `netsh wlan show networks` - Checks for available wireless networks.
- `netsh wlan show drivers` - Displays wireless driver information.
- `ncpa.cpl` - Opens Network Connections.
- `services.msc` - Used to investigate and restart WLAN AutoConfig.
- `devmgmt.msc` - Opens Device Manager to inspect hardware and drivers.
- `msinfo32` - Displays system and hardware information.

### Resolution

Identified a recent manufacturer update that appeared to have introduced a driver compatibility issue. Rolling back the update successfully restored wireless network discovery and connectivity.

### Reflection

This investigation strengthened my understanding of wireless network troubleshooting and the relationship between hardware, drivers and the operating system.

I learned that successful hardware detection does not necessarily indicate full device functionality, and that even the latest drivers can introduce compatibility issues.

The experience also reinforced the importance of investigating recent system changes when diagnosing sudden technical failures.

### Key Takeaways
- Driver updates can introduce regressions.
- Hardware recognition does not guarantee functionality.
- Driver rollback is a valuable troubleshooting technique.
- Wireless network discovery occurs before DHCP and DNS become relevant.

### Next Steps
- Explore Windows Reliability Monitor (`perfmon /rel`).
- Investigate driver and hardware errors using Event Viewer.
- Develop a deeper understanding of driver, firmware and hardware interactions.
