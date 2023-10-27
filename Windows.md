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

# Scheduled Tasks Can Wake Computer (Even from Hibernate?)
To list current items that will wake the computer:  
(as Admin:) `powercfg /waketimers`