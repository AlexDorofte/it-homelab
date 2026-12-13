# How I set up a helpdesk in Jira Service Management

**Goal:** a ticketing system for the homelab, like a real IT support team would use.

1. Signed up for Atlassian and opened Jira
2. Created a new space using the **IT service management** template, named **IT Help Desk**
3. Added fake employees as customers under Customers (Fiona, Mike, Joe and others)
4. Created tickets using the **Get IT help** request type and the "Raise this request on behalf of" field
5. Used queues (All open, and a custom Solved queue) to track work

<img width="1889" height="908" alt="Jira summary" src="https://github.com/user-attachments/assets/35a9bfcb-5e7c-4bab-a5fe-e2245ce3d0f3" />


## Problems I hit
- **Couldn't choose who raised the ticket:** the "on behalf of" field defaulted to me. Fixed by adding the fake users as customers first and searching for them by name
- **Customers showed as email addresses:** invited customers have no profile name until they accept, so Jira shows their email. Accepted as a limitation of the lab
- **Resolution dropdown was empty:** my site had no resolution values defined. Fixed by adding them under Settings > Work items > Resolutions
- **Resolved tickets disappeared from the queue:** created a Resolved queue with a JQL filter (`project = HELP AND statusCategory = Done`)

## What I learned
- Queues are filtered views of tickets, so I can build my own
- Jira treats a ticket as finished when its resolution is set, and customers only get the "resolved" notification then
- Fake users in a lab need an example or reserved email domain, so no real invitations go out
