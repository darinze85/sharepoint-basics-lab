# Exit Lab: Teardown Checklist

Run this before the trial ends. Only remove what this lab created, and check whether other labs in the same tenant still need a user or guest.

## 1. Save evidence first

- [ ] Take any remaining screenshots.
- [ ] Black out the tenant name, URLs that contain it, account addresses and the guest's email.
- [ ] Confirm the write-up and README are committed to the repo.

## 2. Remove the guest's access

- [ ] On `HR-Team`, select `Document.docx` > **Manage access** and remove the guest's link.
- [ ] Microsoft Entra admin center > **Users**: filter to guests, select the lab guest and **Delete**.
- [ ] Optional: under **Deleted users**, permanently delete the guest. This can't be undone.

## 3. Unregister the hub

- [ ] SharePoint admin center > **Active sites** > `Company-News` > **Hub** > **Unregister as hub site**.

A hub site has to be unregistered before it can be deleted.

## 4. Delete the sites

- [ ] **Active sites** > `HR-Team` > **Delete**. This also deletes its Microsoft 365 group and the group's resources, including the `Confidential` folder and the `Policies` library.
- [ ] **Active sites** > `Company-News` > **Delete**.

## 5. Check tenant settings

- [ ] **Policies** > **Sharing**: confirm SharePoint and OneDrive still show **Anyone**, the level recorded at the start. The lab did not change it.

## 6. Verify

- [ ] Neither site appears under **Active sites**.
- [ ] Both appear under **Deleted sites** (the group-connected site can take a while).
- [ ] The `HR-Team` group is gone from **Active teams & groups**.
- [ ] The guest no longer appears under **Users**.
- [ ] The old guest link no longer opens the file.

## Retention

Deleted sites are kept for 93 days, but deleted Microsoft 365 groups for only 30 days. Both can be restored within those windows.

## Test user

Keep the test user if the Intune or Entra labs still use it.
