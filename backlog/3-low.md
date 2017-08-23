

Low
---
* @backup: store backups in greater interval (weekly, last 10, ... lets see how big such a file can get) => @TEST create load test infra!
* enhance window descriptor: make reusable for others; remember by display
* ChangesChecker it would be nicer to continue after saving, but this is somehow complicated because of the EventBus which works asynchronously
* rich text editor: incorporate html editor from http://memoranda.sourceforge.net
* [2] investigate/use https://github.com/kotlin-projects/kotlin-swing
- warum ist im database.log ganz viel disconnects?! logged der tatsaechlich jeden app startup mit? kann man das sauberer/besser machen?!
* BUG: internet connection check at startup false negatives!
* @invoicing: https://www.fastbill.com
* ModificationChecker.checkModificationsAndUpdateIsEnabledField this gets called way too often; rethink whole architecture!
* @auto updater: if on windows, suggest to download EXE not JAR (check for mac as well)
* @acupuncture
    - cancel search with ESC, else hide window on ESC
    - tree node view component, wo man jeden meridian einzeln auf/zuklappen (klick auf meridian oeffnet uebersicht)
* fulltext search
* wenn TCM props CTRL+A zweimal, dann ist speichern button nicht enabled BUG!
* zungen/puls props mit kuerzel versehen, dieses in UI zusaetzlich rendern, auf schummelzettel drucken, auf protokoll nur kuerzel vermerken
* nice mac DMG window (background image)
* search for clients
* use some nice drag'n'drop feature
* ad appointment:
    * view size distribution of appointment vs treatment
    * cleanup window form: start end time in separate row; check if end > start; bigger
    * center window on show
    * be able to save at very first show
* to scale images use scalrb
* [2] check for database lock file
* konkurrenz analyse
  * http://www.clinicsense.com/tour/
  * http://www.bodyworkbuddy.com/
* alle textfields/areas immer TRIM (???)
* backup zielordner auswaehlen (sollte nicht dort liegen, wo ~/.gadsu liegt!
* switch to HSQLDB's new UUID type for ID columns
* @TECH: use custom AOP annotation to ensure transaction safety
* [2] REFACT: split ClientViewController for master and detail
* @UI: https://tips4java.wordpress.com/2010/11/28/combo-box-popup/
* @Languages check default system property for language (luxury: configurable via preferences)
* @UI: JDatePicker seems to support JodaTime (see their website) 
* read jasper: http://www.tutorialspoint.com/jasper_reports/jasper_report_sections.htm
* when tracing in SqlJdbcX, then avoid linefeeds in log output
* testdata creator
  - 100 clients
  - random 0-30 treatments
  - random 0-4 appointments
  - 70% hat bilder
  - 50% male/female
  - birthday sodass alter 20-60 jahre
* use LocalDateTime, LocalTime
* use DateRange
* fuer "when", "in", ... eigene extension methods machen mit synonym um backticks zu umgehen
* @check modifications: wenn klient bearbeiten, dann anderen klient gehen, dann dialog "speichern" klick, dann sollte der andere klient ausgewaehlt sein, nicht der alte (sonst ist ein zweiter unnoetiger klick notwendig)
* @backup: in preferences (anklickbaren a la reveal folder) pfad zum backup ordner + "backup now" button
