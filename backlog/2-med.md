
Med
---
* view size distribution of appointment vs treatment
* [2] add /scripts/backup_db.sh script to mac a local copy on my machine
* [3] client master list soll nicht horizontal scrollable sein => "Mail: max@mu ..." mit dots hinten dran abschneiden wenn zu lang
   - auch so beim namen?
* [2] ad acupunct detector: hover tooltip popup with short description and icons (tags like quellpunkt/bo/yu)
* [?] speichern shortcut funktioniert nicht gscheit
* [1] in client.appointments auch vergangene termine anzeigen (farblich hervorheben), damit man daraus einfach neue treatments erstellen kann
* [2] SQL skript schreiben um zu schauen welche klienten gender = UNKNOWN (evtl mit startAction, wo man SQL skript uebergibt)
* [2] LG und KG auswaehlbar als meridiane in treatment view
    * [4] evtl sogar andere sondermeridiane auch noch; evtl iokai unterscheidbar; evtl meridian sektionen sogar
* ? bigger client pic in main tab
* [8] icon idee
    - zb: jede behandlung hat drei "kuebeln"
    - rechts gibts eine sidebar mit drei kasterln wo "steinchen" drinnen sind,
    - zb steinchen inhalt (technik): Le, Bl, ... jedes kann man mit text versehen. oder auch steinchen bein/arm/...?
    - zb steinchen zustand: kopfweh, schlaf, ...
    - idea: wenn man auf steinchen doppelklickt, welches schon im kuebel ist, dann geht popup auf, zb um spezifische akupunkturpunkte auszuwaehlen => das verlinken mit akupunkturpunkt
* [1] @appointments: als tooltip when hovered, dann die notiz anzeigen (falls vorhanden)
* [?] minor BUG: wenn "inaktivieren von klienten", dann list rendering funkt nicht ganz
* [1] BUG: wenn klient deaktiverieren, respect view option (show/hide inactives) and hide client
* [1] breitere textfelder: mail, strasse
* [2] @list hoehe: die haben ja defaultmaessig immer 8 rows visible :> runterstellen, dann sollte das layout auch weiter runter resizable gehn
* [2] wenn enter druecken in textarea, dann gleich ein "* " hinzufuegen (auto-list feature)
* ? client.wohnort weg, wenn eh unter contact.city gibt
* ? die textareas sind in hoehe nicht mehr variabel! :(
* [1] UX: wenn mit ctrl-arrow klientin durchscrollen, dann soll scrollbar mit scrollen damit aktiver klient auch gleich sichtbar ist
* [2] UI: statt "[NOTIZ]" einen horizontal ruler rendern
* [?] resizing of multiproperties (especially increase TCM note height)
  * wenn edit mode, dann mehr height in anspruch nehmen
* [2] display honey icon next to person (only show this icon during winter time tough)
* [1] UX BUG: nachdem geburtsdatum eingetippt und enter druecken, sollte fokus korrekt sein (spring irgendwohin!)
* [1] on mouse over fuer hara diagnose fields
* [2] UX: wahlfrei in treatments navigieren, nicht nur links/rechts, sondern auch zb durch nummerneingabe/dropdown direkt hin
* when client changes detected, user confirms, then select the clicked one to save one click
* [1] UX: automatically scroll to far left in textfields (on update)
* ... eh schon?! [1] add system property GADSU_DIR which changes the default ~/.gadsu/ setting
* [1] add DB constraint that firstName+lastName combination is unique!
* [4] BUG: wenn aenderung verwerfen, treatment list ist leer!
* [4] BUG: treatment list selection onNew
* [4] cancel button for async dialog
* [4] WebLatestVersionFetcher return withTimeout(CONNECTION_TIMEOUT) {
* @BackupModule: BackupAssist(GADSU_DATABASE_DIRECTORY) ... GADSU_DATABASE_DIRECTORY is WRONG! see PersistenceModule, as it could be different (set via CLI args)
* ad appointment:
    * cleanup window form
    * start end time in separate row; check if end > start; bigger
    * center window on show
* @backup
    * zielordner auswaehlen (sollte nicht dort liegen, wo ~/.gadsu liegt!
    * in preferences (anklickbaren a la reveal folder) pfad zum backup ordner + "backup now" button
    * store backups in greater interval (weekly, last 10, ... lets see how big such a file can get) => @TEST create load test infra!
* enhance window descriptor: make reusable for others; remember by display
* @acupuncture
    - cancel search with ESC, else hide window on ESC
    - tree node view component, wo man jeden meridian einzeln auf/zuklappen (klick auf meridian oeffnet uebersicht)
* testdata creator
  - 100 clients
  - random 0-30 treatments
  - random 0-4 appointments
  - 70% hat bilder
  - 50% male/female
  - birthday sodass alter 20-60 jahre
