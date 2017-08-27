
Med
---
* (100) when client changes detected, user confirms, then select the clicked one to save one click
    * ChangesChecker it would be nicer to continue after saving, but this is somehow complicated because of the EventBus which works asynchronously
* (100) BUG: wenn mit CMD+rauf/runter klient wechseln waehrend unsaved changes sind => dialog kommt immer wieder (endless) trotz "Abbrechen" klicken
* (8) zungen/puls props mit kuerzel versehen, dieses in UI zusaetzlich rendern, auf schummelzettel drucken, auf protokoll nur kuerzel vermerken
* (6) client master list soll nicht horizontal scrollable sein => "Mail: max@mu ..." mit dots hinten dran abschneiden wenn zu lang
   - auch so beim namen?
* (100) speichern shortcut funktioniert nicht gscheit
* (6) LG und KG auswaehlbar als meridiane in treatment view
* (12) andere 6 sondermeridiane unterstuetzen
* (12) klassische von iokai unterscheidbar in treated meridians
* (12) evtl meridian sektionen sogar
* ? bigger client pic in main tab
* [8] icon idee
    - zb: jede behandlung hat drei "kuebeln"
    - rechts gibts eine sidebar mit drei kasterln wo "steinchen" drinnen sind,
    - zb steinchen inhalt (technik): Le, Bl, ... jedes kann man mit text versehen. oder auch steinchen bein/arm/...?
    - zb steinchen zustand: kopfweh, schlaf, ...
    - idea: wenn man auf steinchen doppelklickt, welches schon im kuebel ist, dann geht popup auf, zb um spezifische akupunkturpunkte auszuwaehlen => das verlinken mit akupunkturpunkt
* [1] breitere textfelder: mail, strasse
* [2] @list hoehe: die haben ja defaultmaessig immer 8 rows visible :> runterstellen, dann sollte das layout auch weiter runter resizable gehn
* ? client.wohnort weg, wenn eh unter contact.city gibt
* ? die textareas sind in hoehe nicht mehr variabel! :(
* [1] UX: wenn mit ctrl-arrow klientin durchscrollen, dann soll scrollbar mit scrollen damit aktiver klient auch gleich sichtbar ist
* [2] UI: statt "[NOTIZ]" einen horizontal ruler rendern
* [?] resizing of multiproperties (especially increase TCM note height)
  * wenn edit mode, dann mehr height in anspruch nehmen
* [2] display honey icon next to person (only show this icon during winter time tough)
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

