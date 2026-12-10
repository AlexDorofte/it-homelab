# How I created a Windows 11 virtual machine

**Goal:** a safe test device for Intune, separate from my own PC.

1. My PC runs Windows 11 Home, which has no Hyper-V, so I used VirtualBox
2. Downloaded the Windows 11 ISO from Microsoft
3. Created the VM with [6 GB] RAM, [4] CPUs and a [64 GB] disk
4. Installed Windows 11 Pro without a product key (it runs unactivated)
5. Took a snapshot of the clean install

<img width="817" height="410" alt="Virtual Machine set up" src="https://github.com/user-attachments/assets/851527ec-a581-473a-805c-5fcbb6706649" />


## Problems I hit
- **Setup demanded a product key:** I had left unattended installation on. Fixed by ticking "Skip Unattended Installation"
- **VM failed to boot:** the ISO wasn't mounted in the virtual DVD drive. I mounted it and retried
- **Black screen after install:** I increased the RAM and CPU count and changed the display settings (more video memory, 3D acceleration off)

<img width="1369" height="987" alt="Virtual Machine error" src="https://github.com/user-attachments/assets/46c42ab0-adec-46de-9301-66fd6074e0bb" />


## What I learned
- Windows 11 Pro is needed to join a company tenant, and Home can't
- Snapshots let me roll back if something breaks
