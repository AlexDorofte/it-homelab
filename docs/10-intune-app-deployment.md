# How I deployed an app with Intune

**Scenario:** the company wants ChatGPT available on all IT devices.

1. Opened Intune, Apps > Windows > Add
2. Chose Microsoft App Store(new) and selected ChatGPT
3. Assigned it as Required to the IT group
4. Synced the VM and waited for the install

<img width="782" height="1226" alt="Create the app" src="https://github.com/user-attachments/assets/25c4e843-4c56-489b-be8b-2daeb37c300d" />



## Result
<img width="1068" height="874" alt="Chatgpt install notification VM" src="https://github.com/user-attachments/assets/adf343fc-b3f1-4749-b8e6-6238ffb126ae" />



## What I learned
- "Required" apps install automatically, "Available" apps are installed by the user from the Company Portal
- Deploying an app that's already installed doesn't prove the deployment worked, so I tested with Notepad
