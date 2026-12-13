# IT Home Lab

A simulated IT environment for a fictional 10-person company, built to practise the day-to-day work of IT support and junior cloud roles. Everything here is documented step by step, with screenshots and the problems I ran into.

**Note:** all users, devices and tickets are fake lab data.

## What I built

| Area | Tools | What I practised |
|---|---|---|
| Identity | Microsoft Entra ID | Creating users and groups, resetting passwords, disabling accounts, restoring deleted users |
| Devices | Intune, Windows 11 VM (VirtualBox) | Joining a device to a tenant, enrollment, configuration policy, app deployment |
| Helpdesk | Jira Service Management | Ticket queues, customers, priorities, internal notes, customer replies, resolution |
| Cloud | Azure | [Planned: small VM, network rule, cost control] |

## Documentation

**Identity (Entra ID)**
- [Create a user](docs/01-entra-users.md)
- [Reset a password](docs/02-reset-password.md)
- [Disable an account](docs/03-disable-account.md)
- [Delete and restore a user](docs/04-delete-restore-user.md)

**Devices (Intune)**
- [Virtual machine setup](docs/05-virtual-machine-setup.md)
- [Join a device to the tenant](docs/06-join-device-to-tenant.md)
- [Assign an Intune licence](docs/07-assign-intune-licence.md)
- [Intune enrollment troubleshooting](docs/08-intune-enrollment.md)
- [Intune policy](docs/09-intune-policy.md)
- [App deployment](docs/10-intune-app-deployment.md)

**Helpdesk (Jira Service Management)**
- [Jira setup](docs/11-jira-service-management-setup.md)
- [Tickets I handled](docs/12-helpdesk-tickets.md)

## Troubleshooting highlights
- **Device joined but missing from Intune:** it joined before the licence and MDM scope existed, so I rebuilt it in the right order
- **Admin center rejected my personal account:** created a dedicated admin account for admin tasks
- **Policy showed Succeeded but didn't work:** found that Edge's homepage and startup page are different settings
- **Resolution list empty in Jira:** no values were configured, so I added them in settings

## What I learned
- Joining a device and enrolling it in management are separate steps, and the order matters
- A "success" status doesn't prove the result, so I always check on the device
- Clear ticket notes help both the user and the next colleague

## Next
- [ ] Azure: small VM, network rule, budget alert
- [ ] Study for Microsoft [AZ-900 / MS-900]

## About me
Computer Science graduate moving into IT support. Based in Copenhagen.

## What I'm building
- [x] Users and groups in Microsoft Entra ID
- [x] Device management with Intune
- [ ] Helpdesk tickets in Jira Service Management
- [ ] A small Azure virtual machine

## Documentation

- [Virtual machine setup](docs/05-virtual-machine-setup.md)
- [Join a device to the tenant](docs/06-join-device-to-tenant.md)
- [Assign an Intune licence](docs/07-assign-intune-licence.md)
- [Intune enrollment troubleshooting](docs/08-intune-enrollment.md)
- [Jira Service Management setup](docs/11-jira-service-management-setup.md)
- [Helpdesk tickets](docs/12-helpdesk-tickets.md)

## About me
Computer Science graduate moving into IT support. Based in Copenhagen.
