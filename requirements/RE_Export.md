
* Export whole data to XML
* use xstream (some PoC already done!)
* import as well
  * needs versioning, but for now dont support automatic migration.
* auto BACKUP feature based on export function (save to GADSU_DIR, can be imported via CLI args)
  * versioning! copy each db version to own package?! use dbmigrator to migrate exported data to current version! ;)
