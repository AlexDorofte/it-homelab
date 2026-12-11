# How I created and deployed an Intune policy

**Scenario:** the company wants all work devices to default the Microsoft Edge homepage to https://www.google.com

1. Opened Intune, Devices > Configuration > Create > New policy
<img width="1489" height="1006" alt="Create new policy" src="https://github.com/user-attachments/assets/41712570-4b88-4c10-89e8-6b9e225fce20" />

2. Chose Windows 10 and later, Settings catalog
<img width="584" height="262" alt="Create a profile for policies" src="https://github.com/user-attachments/assets/0d5bd060-b5f3-4c9f-b258-29556a39ba1b" />


3. Named it "lab - microsoft edge homepage policy"
4. Added the setting [Microsoft Edge] with the value [https://www.google.com]
5. Assigned it to the IT group
6. Synced the device and waited for the status
<img width="836" height="1196" alt="Confirmation of profile policy" src="https://github.com/user-attachments/assets/54ea3590-ab7e-45fa-a2b0-60911935f83f" />


<img width="1480" height="406" alt="Policy list" src="https://github.com/user-attachments/assets/9c597960-451a-4ab2-9943-53bc1b238644" />

<img width="1494" height="748" alt="Device sync" src="https://github.com/user-attachments/assets/6f2ed2b8-8819-48f4-a92f-503d64a376e1" />


## Result
<img width="980" height="283" alt="Successful policy deploy intune" src="https://github.com/user-attachments/assets/5236551e-95af-440e-a1cd-fd2c4e162111" />
<img width="1071" height="872" alt="Successful policy deploy" src="https://github.com/user-attachments/assets/6be54868-8f9b-44f6-a83c-a3365a20d9fc" />



## What I learned
- Policies are assigned to groups, not to individual users
- A policy takes a few minutes to reach the device
