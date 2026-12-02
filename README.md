# SharePoint Online Basics Lab

A short, beginner-level SharePoint Online lab in a Microsoft 365 trial tenant. It used an admin account, a standard test user, an external guest and dummy files only.

## What I did

- Created a group-connected team site and a communication site, and linked them with a hub site
- Compared member and read-only access, and traced an unexpected Edit permission with **Check Permissions**
- Broke inheritance on a folder, gave it different access, then deleted the unique permissions
- Shared a single file with an external guest, and saw a site-level setting block external sharing
- Built a document library with a choice column, a filtered view and version history, and restored an earlier version

## Files

| File | Contents |
|---|---|
| [sharepoint-basics-lab.md](sharepoint-basics-lab.md) | Full write-up: concepts, configuration, verification, troubleshooting and takeaways |
| [exit-lab.md](exit-lab.md) | Teardown checklist |

## Environment

- Microsoft 365 trial tenant with SharePoint Online
- SharePoint admin center and the SharePoint web interface

## Not covered

Power Automate, retention, sensitivity labels, search, migration and SharePoint administration with PowerShell.

## Privacy

Tenant names, account addresses and the guest's email are left out. Site URLs use placeholders such as `https://<tenant>.sharepoint.com/sites/HR-Team`.
