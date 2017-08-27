High
------------------------------------------------------------

* split name in: public nickname, internal nickname, official first name, official last name; required for: #80
## Client List

* (8) client reordering on changes (change name, en/deactivation)
* (40) client search! (plus filtering, flags/state)
* (20) client manual sorting

## New Features

* (12) new window showing 5 previous treatments (click open client / treatment) and 5 upcoming appointments (click open client; open gcal event in browser)

## UI

* (10) BUG: wenn client bearbeiten (unsaved changes), dann bild hinzufuegen/aendern => gehn die changes verloren!
* (2) view size distribution of appointment vs treatment
* (4) ad acupunct detector: hover tooltip popup with short description and icons (tags like quellpunkt/bo/yu)
* (4) in client.appointments auch vergangene termine anzeigen (farblich hervorheben), damit man daraus einfach neue treatments erstellen kann
* (4) wenn enter druecken in textarea, dann gleich ein "* " hinzufuegen (auto-list feature)
* (1) BUG: nachdem geburtsdatum eingetippt und enter druecken, sollte fokus korrekt sein (spring irgendwohin!)
* (2) on mouse over fuer hara diagnose fields
* (4) UX: wahlfrei in treatments navigieren, nicht nur links/rechts, sondern auch zb durch nummerneingabe/dropdown direkt hin
* (1) UX: automatically scroll to far left in textfields (on update)

## Tech

* deprecated stuff (kpot) rausziehen
* (2) add /scripts/backup_db.sh script to mac a local copy on my machine
* (2) SQL skript schreiben um zu schauen welche klienten gender = UNKNOWN (evtl mit startAction, wo man SQL skript uebergibt)
