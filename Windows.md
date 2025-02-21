# Win11 File Explorer Classic Context Menu
(by default indirected behind the "Show more options" item of the new context menu)  
`HKEY_CURRENT_USER\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32`  
`(Default)=(REG_SZ)""` (blank)  
https://pureinfotech.com/bring-back-classic-context-menu-windows-11  
https://allthings.how/how-to-show-more-options-by-default-in-windows-11-file-explorer/

# Win11 Windows Update Don't Auto Reboot
Likely have to create the key path:
```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Update\AU
    NoAutoRebootWithLoggedOnUser = (REG_DWORD) 1
```

# Scheduled Tasks Can Wake Computer, Even from Hibernate
See DriverGuru [there](https://github.com/sonorhcnysa/TechNotes/wiki/Windows#scheduled-tasks-can-wake-computer-even-from-hibernate)
> In hibernate your motherboard is still getting standby power, +5SB (as it is even when the OS is shut down). If it wasn't, your power button wouldn't work. Standby power allows the wake timers on the motherboard to wake the machine from either hibernate or sleep (the motherboard doesn't know the difference between these, and doesn't do anything different for them).

> This is implemented in the motherboard's time-of-day clock, which has a feature not > unlike an alarm clock. If the OS hibernates or sleeps but has a scheduled wakeup time, the "alarm clock" is simply programmed to effectively press the power button at the appropriate time. It doesn't require the OS to be running any more than does timekeeping while the machine is hibernated.  

To list current items that will wake the computer:  
(as Admin:) `powercfg /waketimers`

Also: [here](https://stackoverflow.com/a/28148903) there's powershell code for finding a `Microsoft-Windows-Power-Troubleshooter` logged event with a Wake Source property that may indicate the responsible party.

# Sleep from Keyboard
(If using a keyboard without a power button, or power button is configured to do something other than sleep)  
  
**Win + X** > **U** > **S**  

# Persistent Priority Class for Programs
https://answers.microsoft.com/en-us/windows/forum/all/how-to-permanently-set-priority-processes-using/2f9ec439-5333-4625-9577-69d322cfbc5e
```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\PROGRAM.EXE\PerfOptions
"CpuPriorityClass"=(REG_DWORD) <priority>
```
where priority:
```
         Low: 1
      Normal: 2
        High: 3
Below Normal: 5
Above Normal: 6
```