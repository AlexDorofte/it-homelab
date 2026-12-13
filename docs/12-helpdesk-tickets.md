# Helpdesk tickets I handled in Jira

**Note:** these are lab scenarios with fake users. Tickets 2-7 were solved using real tasks in my lab tenant. Tickets 8-11 are simulated troubleshooting.

![Queue before](jira_queue_before.png)

## Ticket summary

| Key | Issue | What I did | Status |
|---|---|---|---|
| HELP-2 | Forgot password | Verified identity, reset in Entra ID, forced change at next sign-in | Resolved |
| HELP-3 | New starter account | Created user, added to Sales, assigned licence | Resolved |
| HELP-4 | Account on leave | Disabled the account, kept data and groups | Resolved |
| HELP-5 | Deleted by mistake | Restored from Deleted users within 30 days | Resolved |
| HELP-6 | Edge homepage wrong | Checked edge://policy, updated the Intune policy | Resolved |
| HELP-7 | Notepad++ request | Deployed through Intune as a Required app | Resolved |
| HELP-8 | Laptop slow | Asked for more details | Waiting for customer |
| HELP-9 | Wi-Fi not connecting | Tested another device, planned adapter checks | In progress |
| HELP-10 | Account locked | Checked sign-in logs, planned unlock and MFA review | In progress |
| HELP-11 | Printer not printing | Asked for printer name and error | Waiting for customer |

<img width="1463" height="873" alt="Queue list" src="https://github.com/user-attachments/assets/34eb9667-a551-4529-9b63-d863110f30f9" />


## Example ticket: HELP-2

**Summary:** Forgot my password and can't sign in

**Description from the user:** Hi, I came back from holiday and can't remember my password. I've tried three times and it says it's incorrect. I need to get into my email and Teams for a meeting at 2pm. Thanks, Fiona

**Internal note:**
> Verified Fiona's identity by callback. Reset her password in Entra ID and set it to change at next sign-in. Temporary password sent separately.

**Reply to the customer:**
> Hi Fiona, I've reset your password. Please sign in with the temporary one I've sent separately, and you'll be asked to choose a new one.

**Resolution:** Fixed

<img width="1573" height="1114" alt="Solved ticket Fiona" src="https://github.com/user-attachments/assets/322677ed-c8cb-4e90-aa43-94caecd2f49d" />

<img width="1571" height="668" alt="Solved list" src="https://github.com/user-attachments/assets/eb187733-6f8e-478b-95bd-3696d2c44a18" />



## What I learned
- Good tickets have a clear description, an internal note for colleagues and a plain-language reply for the user
- Priority and status make the queue easy to scan
- Asking for more details early saves time on vague tickets
- Many support tasks link back to the identity and device tools in this lab
