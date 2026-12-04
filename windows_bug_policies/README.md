# Reset Win10 Policies

A Windows batch script that helps fix the **"Some settings are managed by your organization"** message in Windows 10 by resetting local group policies, restoring default security settings and removing policy-related registry keys.

The script also includes registry backup and restoration options, allowing you to save the affected registry keys before making changes and restore them later if needed.

> **Disclaimer:** This script modifies security settings, deletes policy-related registry keys and removes local Group Policy folders. It creates a system restore point before resetting, but use it at your own risk. Do not use it on work or school-managed machines.

---

## How It Works

The script runs with administrator privileges and provides a simple menu with three main operations.

### Menu Options

**1. Reset Windows Policies (No Backup)**

Runs the original reset procedure without creating a registry backup.

The process includes:

* **Restore Point:** Creates a `LocalGroupPolicy` system restore point.
* **Security Database:** Uses `secedit /configure` to re-apply the default security template (`defltbase.inf`).
* **Group Policy Folders:** Removes `GroupPolicy` and `GroupPolicyUsers` from `System32`.
* **Registry Cleanup:** Deletes the policy-related registry keys under `HKCU`, `HKLM` and `WOW6432Node`, including `WindowsSelfHost` and Windows Update policy entries.
* **Policy Refresh:** Runs `gpupdate /force` to apply the changes.

**2. Backup Registry**

Creates backups of all registry branches targeted by the reset operation.

* Exports each registry branch into an individual `.reg` file.
* Skips registry keys that do not exist.
* Saves all backup files in the same directory as the batch script.
* Uses a timestamp-based identifier to prevent backups from overwriting each other.

Example backup files:

    PolicyBackup_20261204_103000_01.reg
    PolicyBackup_20261204_103000_02.reg
    PolicyBackup_20261204_103000_03.reg

**3. Restore Registry Backup**

Restores previously exported registry keys using their backup identifier.

* Automatically finds all matching `.reg` files in the script directory.
* Imports all files associated with the selected backup.
* Requires confirmation before restoring.
* Allows multiple backups from different dates to coexist.

> Note: Registry restoration merges the exported registry data into the current registry. It does not automatically remove values or keys created after the backup.

### Reboot Prompt

After resetting policies or restoring a registry backup, the script asks whether Windows should be restarted.

* **Y:** Immediately restarts Windows.
* **N:** Returns to the main menu.

---

## Installation & Run Steps

### 1. Download the Script

Download the batch file and save it as:

    reset_policies.bat

### 2. Run It

Double-click the file or execute it from a terminal:

    reset_policies.bat

If it is not running as administrator, it automatically requests elevation through PowerShell. Accept the UAC prompt.

### 3. Select an Operation

Choose one of the available menu options:

1. Reset Windows Policies.
2. Backup Registry.
3. Restore Registry Backup.
4. Exit.

### 4. Reboot (If Required)

After completing a reset or restoration, choose whether to restart Windows immediately.

---

## Requirements

* Windows 10
* Administrator privileges
* PowerShell (included with Windows)

---

## Important Notes

* Registry backups only cover the registry branches targeted by this script.
* The `secedit` operation also modifies security configuration, which is not included in the registry backup.
* Restoring a registry backup does not restore the deleted Group Policy folders or reverse changes made by `secedit`.
* Policies enforced by domain management, MDM or other organization-level management systems may be reapplied.
* Keep all backup `.reg` files together in the same directory as the batch script.

---

## AI Usage Declaration

AI tools were used to assist with:

* **Menu layout:** Adding menu options and registry backup.
* **Documentation Support:** Structuring and updating this README file.
