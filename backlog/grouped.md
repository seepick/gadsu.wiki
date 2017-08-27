
Tech
------------------------------------------------------------
--- maybe split into several gradle modules? (speed things up)
--- DMG with Applications alias
--- [1] LOG should be a rolling file appender! (currently one big, exploding file with 10MB after several months only)

Test
------------------------------------------------------------
* use powermock (as much is final in kotlin)
* @ClientServiceImplIntegrationTest use guice support for integration tests instead
* investigate: http://jetbrains.github.io/spek/
* good UI test code sample: https://github.com/UISpec4J/UISpec4J/blob/master/uispec4j/src/test/java/org/uispec4j/PanelTest.java
* code cov schauen ob man bereiche excluden kann
* @ClientSpringJdbcRepositoryTest hamcrest-bean would be nice ;) assertThat(actualSaved, theSameAs(newClient.withId(generatedId)).excludePath("Client.Created"))
* investigate: custom hamcrest matcher for kotlin
* with guice enabled tests: build testinfra/guice.kt

Tcm
------------------------------------------------------------
* TCM opt: koerperhaare (siehe myshiatsu)
* je nachdem ob mann/frau andere TCM props verfuegbar
* @UI: tcm note (and others) use split view (with grab handle to resize) instead!
* BUG: in TCM lists (not preselected)

GCal
------------------------------------------------------------
* GCal sync erkennt scheinbar keine roulierende termine? (flo)
  - ausserdem sollte kein mail geschickt werden fuer vergangene!
  - ausserdem vorsicht beim namen, zb "001 okc diane" (sowieso nicknames trennen in external und internal, daneben vorname und nachname)
* ! gcal sync: crash beim namen dropdown!
  - kein confirm mail default enabled wenn date in past
  - gesamten namen rendern, inkl nickname, da im kalender eher damit arbeiten + bild rendern!
* im gcal event auch eintragen welche behandlungs nummer das ist
* @gcal sync: nicht nur anzeigen wieviele termin imported, sondern auch wieviele mails verschickt
  * gcal sync: resync local appointments if there was no internet connection
* BUG: if create new appointment, then google gcal sync opens up, then simply close browser => app hangs

------------------------------------------------------------

Protocol
------------------------------------------------------------
* BARBARA: Dann noch eine Kleinigkeit, ich würde den Punkt Inhalt nach dem Punkt Diagnosen: Hara
           setzen, da sich die Behandlung ja unter anderem aus der Haradiagnose ableitet.
* ad sammelprotokoll: am anfang auflistung mit datums wann wieviele behandlungen in vergangenheit waren (+wieviele auf diesem sammelprotokoll drauf sind)
* page number
* ! BUG: bold formatting gets lost after pdf page merging
* wenn kein username in preferences eingestellt, dann warning ausgeben (evtl gleich mit moeglichkeit den namen zu setzen direkt!)
* @sammelprotokoll print => busy indicator/progress dialog
* @sammelprotokoll generator wizard: remove "beschreibung" field
* [1] nachdem test sammelprotokoll gedruckt, bleibt dialog hinterm mainframe picken :-/

Luxury
------------------------------------------------------------
* erinnerungsmail, kurz vorm treatment mail ausschicken (nur wenn client danach explizit fragt)
* in prefs einstellbar ob visible J/N: treatment goal, donation, category
* java help system: missuse as TCM help system
* schummler erstellen: vorbereitung und durchfuehrung (fenster lueften, wohnung zeigen, aufklaeren)
* fulltext search
* wenn treatment goal setzen, dann kein neustart erforderlich (gleich rendern)
* WYSIWYG text editor!
* doodle integration (a la steffi)
- user profile pic croppen wenn nicht gleiche seitenverhaeltnisse dialog (daweil nur automatisch wo was wegschneiden)
* GADSU client ranking
	- smart way of auto-order clients
	- top clients on top (most points)
		* TC (0.2pt) - time created: count days diff to today; the more the better
		* CT (5.0pt) - count treatments: pro behandlung
		* TLT (1.0pt) - time last treatment: je aktueller, desto mehr punkte; 30 - 0 pkt
	- SAMPLES (today = 1.6.2010)
		A: "recht aktueller client"
			created = vor 2 monaten: 1.4.2010 ... 60 TC * 0.2pt => 12PT
			treatments = 4 CT * 5pt => 20PT
			last treat = gestern: 30.5.2010 ... 30 - 1 TLT = 29 * 1.0pt => 29PT
			===> 12 + 20 + 29 = 61PT
* use the yet existing 5E view; select element to highlight focus to work on
* ad windows UI: dass tab content transparent ist, ist unter win schirch (wird weiss!); dont use JFrame but JWindow instead (jframe leads to ugly taskbar icon)
* ad windows install: installs the exe, registers in OS; it should be possible to pin it on the taskbar!!!; create desktop shortcut
* xml export (base64 encode image; dont need to think about import from XML, or do we?)
* encrypt DB with password
