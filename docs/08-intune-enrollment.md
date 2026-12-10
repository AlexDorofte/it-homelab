# How I got the device to enroll in Intune

**Problem:** the VM showed in Entra but the Intune device list was empty.

## What I checked
1. The device appeared in Entra under All devices
2. James had the Intune licence
3. MDM user scope was set to All

## The fix
The device had joined *before* the licence and MDM scope were ready, so it never enrolled automatically.

1. Opened Command Prompt **as administrator** (the first attempt failed with "this procedure requires elevation")
2. Ran this command:

```
%windir%\system32\deviceenroller.exe /c /AutoEnrollMDM
```

3. Waited about [10-15] minutes
4. The device appeared under Devices > Windows in Intune

<img width="1493" height="443" alt="Intune device" src="https://github.com/user-attachments/assets/2d986bbb-2be1-4af7-83d5-56a163f86b0d" />


## What I learned
- Joining a device and enrolling it in Intune are two different things
- Licence, MDM scope and the order of setup all matter
- "Requires elevation" means the command needs an administrator prompt
