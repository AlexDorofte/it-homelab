# How I got the device to enroll in Intune

**Problem:** the VM showed in Entra but the Intune device list was empty.


## What I checked
1. The device appeared in Entra under All devices
2. James had the Intune licence
3. MDM user scope was set to All

All three were correct, so the settings weren't the cause.

## Cause
I had joined the device to the tenant *before* the Intune licence and MDM scope were set up, so it never enrolled automatically.

## The fix
1. Tried forcing enrollment with a command, but it needed an administrator prompt
2. Deleted the old device from Entra and deleted the VM
3. Created the VM again and installed Windows 11 Pro

<img width="957" height="839" alt="New VM" src="https://github.com/user-attachments/assets/6e1e7857-ea78-4bb5-bbdf-b9f6b1718773" />



4. Chose "Set up for work or school" and signed in as James
5. This time the licence and MDM scope were already in place, and the device appeared under Devices > Windows in Intune

<img width="1493" height="443" alt="Intune device" src="https://github.com/user-attachments/assets/d278e203-6295-47cc-bb3c-8e32522eecf9" />


## What I learned
- Joining a device and enrolling it in Intune are different things
- Order matters: licence and MDM scope first, then join the device
- If a setup is wrong from the start, rebuilding can be faster than repairing it
