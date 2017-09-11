

Low
---
* [1] @appointments: als tooltip when hovered, dann die notiz anzeigen (falls vorhanden)
* (2) wenn exception geworfen, dann im error dialog nicht nur URL anklickbar zu github issue, sondern auch log file direkt aufmachen (zb unter macos "open xxx")
* rich text editor: incorporate html editor from http://memoranda.sourceforge.net
* [2] investigate/use https://github.com/kotlin-projects/kotlin-swing
- [4] TECH: warum ist im database.log ganz viel disconnects?! logged der tatsaechlich jeden app startup mit? kann man das sauberer/besser machen?!
* @invoicing: https://www.fastbill.com
* ModificationChecker.checkModificationsAndUpdateIsEnabledField this gets called way too often; rethink whole architecture!
* BUG: wenn TCM props CTRL+A zweimal, dann ist speichern button nicht enabled
* ... use some nice drag'n'drop feature
* to scale images use scalrb
* [2] check for database lock file
* alle textfields/areas immer TRIM (???)
* TECH: switch to HSQLDB's new UUID type for ID columns
* [8] TECH: AOP logging for all service + repository classes
    * use custom AOP annotation to ensure transaction safety
* [2] REFACT: split ClientViewController for master and detail
* @UI: https://tips4java.wordpress.com/2010/11/28/combo-box-popup/
* @UI: JDatePicker seems to support JodaTime (see their website) 
* read jasper: http://www.tutorialspoint.com/jasper_reports/jasper_report_sections.htm
* when tracing in SqlJdbcX, then avoid linefeeds in log output
* use LocalDateTime, LocalTime
* use DateRange
* @check modifications: wenn klient bearbeiten, dann anderen klient gehen, dann dialog "speichern" klick, dann sollte der andere klient ausgewaehlt sein, nicht der alte (sonst ist ein zweiter unnoetiger klick notwendig)
* konkurrenz analyse
  * http://www.clinicsense.com/tour/
  * http://www.bodyworkbuddy.com/
* recognize "bl1" => autocorrect to "Bl1"
* nice mac DMG window (background image)
* @auto updater: if on mac, suggest to download DMG not JAR (check for windows as well)
* BUG: internet connection check at startup false negatives!
* testdata creator
  - 100 clients
  - random 0-30 treatments
  - random 0-4 appointments
  - 70% hat bilder
  - 50% male/female
  - birthday sodass alter 20-60 jahre
--- @TECH maybe split into several gradle modules? (speed things up)
--- @TECH DMG with Applications alias
--- @TECH [1] LOG should be a rolling file appender! (currently one big, exploding file with 10MB after several months only)



... code generator a big object containing all symptoms (as references!) in flat structure based on original datastructure, to simplify auto completion
object Symptom {
    val KeinSchwitzen = Schweiss.find("KeinSchwitzen")
}
val Schweiss = symptomGroup("Schweiss") {
  symptom("Schwitzen")
  symptom("KeinSchwitzen") {
    containsSymptom("Schwitzen", ...)
  }
  symptom("TrockenerHals") {
    exoFactor = ExoFactor.Trockenheit
    leitsymptomFor = Zang.Lung
    yy = Yin
    substanzBetroffen = Blut
  }
  // (betroffenes) koerperteil enum?
}
