# Pre-Upgrade Preparation
1. Check Requirements
* Confirm your server meets the latest CiviCRM system requirements, especially PHP and MySQL versions.
* Make sure your WordPress version is also compatible.

2. Backup Everything
* Full file backup of your WordPress site (including plugins and CiviCRM).
* Database backup.

3. Note Customizations
* If you’ve modified core CiviCRM or custom templates, export or document changes. [LINK](https://github.com/ColoredCow/goonj/blob/develop/docs/upgrading.md)
* Backup civicrm.settings.php and any custom extensions.

# Upgrade Steps
4. Download the Latest CiviCRM
* Get the latest version from the official site:
https://civicrm.org/download

5. Replace the CiviCRM Plugin Folder
Delete the old CiviCRM plugin files (Do not delete the CiviCRM database tables).

Path: wp-content/plugins/civicrm/

6. Extract the new CiviCRM files and upload the civicrm directory to the same path:
wp-content/plugins/civicrm/

```Do not overwrite the folder. Always delete the old one first to prevent leftover files causing issues.```

# Run the Upgrade Script

7. 
