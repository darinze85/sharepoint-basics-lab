# SharePoint Online Basics Lab

A short hands-on lab in a Microsoft 365 trial tenant covering site types, permissions, sharing controls and document library features. It used an admin account, a standard test user, an external guest and dummy files only.

Site URLs use placeholders, for example `https://<tenant>.sharepoint.com/sites/HR-Team`.

| Part | Topic |
|---|---|
| 1 | Sites |
| 2 | Permissions and inheritance |
| 3 | Sharing |
| 4 | Document library basics |

---

## 1. Sites

### Concepts

| | Team site | Communication site |
|---|---|---|
| Purpose | A team working together | Publishing to a wide audience |
| Microsoft 365 group | Yes | No |
| Typical mix | Most people edit | Few publish, many read |

A **hub site** ties related sites together with shared navigation. Associating a site with a hub doesn't change its permissions.

### Configuration

1. SharePoint admin center > **Sites** > **Active sites** > **Create**.
2. Created a private team site, `HR-Team`.
3. Created a communication site, `Company-News`.
4. Registered `Company-News` as a hub site and associated `HR-Team` with it.

### Verification

- `HR-Team` showed as a **Private group** with a member count, and had a "group is ready" welcome card.
- The `Company-News` hub bar appeared at the top of `HR-Team`.

### Troubleshooting

- **Finding the hub bar:** it is the thin bar above the associated site's own title, on the site itself and not in the admin center.

### Takeaways

- Choose the site type by how people will use it: collaboration or publishing.

---

## 2. Permissions and inheritance

### Concepts

- A group-connected team site gets **Edit** access through its Microsoft 365 group (the Members group). Read-only users can be added to the site's **Visitors** group.
- Permissions are **cumulative**. Adding Read does not remove Edit that comes from another group.
- Folders inherit permissions from their parent until inheritance is broken.
- **Limited Access** usually means a user has a grant on something inside the site. It lets them reach that item without opening the rest.

### Configuration

1. Added the test user to `HR-Team` as a group member.
2. Moved the test user to read-only: **Site permissions** > **Add members** > **Share site only** > **Read**, and removed them from the Microsoft 365 group.
3. Created a `Confidential` folder in **Documents**, stopped inheriting permissions and gave the test user **Edit** on that folder.
4. Restored inheritance with **Delete unique permissions**.

### Verification

Used **Advanced permissions settings** > **Check Permissions**.

| Stage | Result |
|---|---|
| Before the fix | Limited Access (direct), Read (Visitors), **Edit (Members)** |
| After removal from the group | Limited Access (direct), Read (Visitors) |
| Folder with unique permissions | `Document.docx` in the library showed as read-only, while `Confidential` offered **Share** and **Create or upload** |
| Restore | Unique permissions deleted on `Confidential` |

### Troubleshooting

**The test user could still edit after being given Read.**

- **Cause:** I had been working on the wrong site. On `HR-Team`, the user was still in the Microsoft 365 group, so Edit still applied through the Members group.
- **Fix:** Removed the user from the group and reran Check Permissions. Only Read and Limited Access remained.

**Finding the folder's unique permissions.**

- **Fix:** On the site's Advanced permissions page, the yellow banner about differing permissions has a **Show these items** link that leads to the folder.

### Takeaways

- Grant access through groups.
- Keep unique permissions rare because they are hard to audit. The direct folder grant here was for testing only.
- When access looks wrong, run Check Permissions and read **every** source of access.
- Confirm which site you are on before changing permissions.

---

## 3. Sharing

### Concepts

External sharing is set at the **tenant** level and again on each **site**. A site can be stricter than the tenant, and the more restrictive setting applies.

### Configuration

| Scope | External sharing level |
|---|---|
| Tenant (SharePoint and OneDrive) | Anyone |
| `HR-Team` | New and existing guests |
| `Company-News` | Only people in your organization (already set) |

1. Shared `Document.docx` from `HR-Team` with an external guest.
2. Uploaded a dummy text file to `Company-News` and tried to share it with the same guest.

### Verification

| Test | Result |
|---|---|
| Guest opens the shared file | Worked after entering a one-time passcode |
| Guest tries to reach the rest of `HR-Team` | Denied, with an option to request access |
| Share from `Company-News` to the guest | Blocked: "You can only share within your organization." |

I skipped the optional test of tightening the tenant level, so the tenant setting was not changed.

### Troubleshooting

- **No obvious upload option on `Company-News`:** the Documents library was reachable through the gear > **Site contents**.

### Takeaways

- One file can be shared with a guest without giving access to the whole site.
- A site-level restriction blocks external sharing even when the tenant allows it.

---

## 4. Document library basics

### Concepts

- **Columns** add metadata to files.
- **Views** save a filtered or arranged way of looking at a library.
- **Version history** keeps earlier copies. Restoring one adds a new version on top.

### Configuration

1. Created a `Policies` library on `HR-Team`.
2. Added a **Choice** column named `Status` (Draft, Approved, Archived) and gave three files different values.
3. Created and saved a view named **Approved Only**, filtered on `Status`.
4. Set versioning to **major versions**: gear > **Library settings** > **More library settings** > **Versioning settings**.
5. Edited a text file twice, then restored an earlier version.

### Verification

- **Approved Only** showed just the approved file.
- Version history for the edited file:

| Version | Event |
|---|---|
| 1.0 | Initial upload |
| 2.0 | `Status` set to Approved |
| 3.0, 4.0 | Two edits |
| 5.0, 6.0 | Two restores |

### Troubleshooting

- **Versioning settings were hard to find:** they were under **More library settings**.
- **Restored twice:** I wasn't sure the first restore had worked. Version history showed that both had, as 5.0 and 6.0.

### Takeaways

- Changing metadata creates a version, not only editing file content.
- Check version history before repeating a restore.
- Restoring does not erase the versions in between.
