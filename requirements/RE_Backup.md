As a user, I want to be able to export the whole application data which I have entered in a neutral data format (XML), so that I can have a backup which can be imported at some later point, for example when switching from one computer to another.

* EXPORT
  * whole data to XML  to specific location
  * use xstream (some PoC already done!)

* IMPORT
  * by File opens backup folder in .gadsu/
  * needs versioning, but for now dont support automatic migration.

* auto BACKUP feature 
  * save to some GADSU_DIR/backup folder on a daily base (can be imported via CLI args)
  * versioning! copy each db version to own package?! use dbmigrator to migrate exported data to current version! ;)
  * en/disable in Preferences
