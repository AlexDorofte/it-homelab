# How I fixed a missing Intune licence

**Problem:** James's device joined the tenant, but he had no Intune licence, so it couldn't enroll.

## What I did
1. Found the Licenses page in Entra showing "No license assignments found"
2. Tried to open the Microsoft 365 admin center with my personal account and got an error: **personal accounts are not supported**

<img width="753" height="675" alt="M365 Admin Sign in error" src="https://github.com/user-attachments/assets/9b41027c-a095-4cde-a794-83b0410208e2" />


3. Created a dedicated admin account in Entra and gave it the Global Administrator role
4. Signed in to the admin center with that account in a private window
5. Found the licence list empty, so I started the Microsoft Intune free trial using the existing tenant
6. Checked the licence list showed Microsoft Intune Plan 1 with 25 licences available
7. Assigned the licence to James, with his location set to Denmark

<img width="1420" height="576" alt="James licences" src="https://github.com/user-attachments/assets/4286d649-c55c-413b-ac17-d0e6dc296d74" />


## What I learned
- The Microsoft 365 admin center needs a work account inside the tenant, not a personal one
- A user's location must be set before a licence can be assigned
- Use a separate admin account for admin tasks
