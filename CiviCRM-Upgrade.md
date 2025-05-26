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

# Run the database and extension upgrade

7. Now that new files are in place, run:
```cv upgrade:db```
This will run the database schema upgrade process.

8. Upgrade extensions
To upgrade the database schemas for extensions (especially custom ones), run:
```cv ext:upgrade-db```

9. Clear Caches
```cv flush```

10. Test Your Site
After upgrade, visit your CiviCRM dashboard and verify:

* Contacts
* Activities
* Events
* Contributions
* Open all SearchKits and see the data
