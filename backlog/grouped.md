RENE
------------------------------------------------------------
! [2] BACK button in treatment view hervorheben => links unterhalb meridian selector grosses pfeilchen nach links rendern
! [3] bei treatment prev/next button => "2 von 9" rendern
! acupoints db bissi higher ranken (minimal set finishen)
! groesseres bild vom client schon auf hauptseite (evtl mit klick drauf in simple popup; ebenso auf treatment view bzw UEBERALL wo man das foto sieht)
! hat versucht bei blut puls den "0" zu selektieren, damit hats zu nix gfuehrt! weil onFocus schon alles vorselektiert :(
! UJE: wenn in treatment view, hat versucht zu schliessen, und hat app beendet => wollte nicht!! => sollte evtl nur zurueck navigieren, wie erwartet?!
- CTRL+B in menu bar
-  menu item "Ansicht" bietet immer alle globalen navigations aktionen; zb in treatment view, zurueck navigieren zu main/client view
!! BUG: gcal sync funkt nicht, window dahinter
! higher prio fuer treatment table renderer (icons von meridiane, dyntreat ergebnisse)
! wenn neuen klient anlegen, dann "assistent tab" ist disabled (erst wenn yetPersisted enablen)
! mails empfangen checkbox rechts neben mail adresse rendern, in selbe zeile
-- ad website:
	* sagen dass man JAVA braucht
	* feature liste ueberarbeiten, vereinfachen, nur eine sektion auch fuer roadmap
-- [2] eigene website machen
WIN REMARKS
* allgemein bg ist total weiss => soll grau sein
-- breite verschieben von klientliste
- window icon sind default ones (zb about)
-- dragndrop versucht bei meridian selector
// rene hat XLS mit akupunkturpunkte


Test
------------------------------------------------------------
* use powermock (as much is final in kotlin)
* @ClientServiceImplIntegrationTest use guice support for integration tests instead
* investigate: http://jetbrains.github.io/spek/
* good UI test code sample: https://github.com/UISpec4J/UISpec4J/blob/master/uispec4j/src/test/java/org/uispec4j/PanelTest.java
* code cov schauen ob man bereiche excluden kann
* @ClientSpringJdbcRepositoryTest hamcrest-bean would be nice ;) assertThat(actualSaved, theSameAs(newClient.withId(generatedId)).excludePath("Client.Created"))
* with guice enabled tests: build testinfra/guice.kt

Tcm
------------------------------------------------------------
* TCM opt: koerperhaare (siehe myshiatsu)
* je nachdem ob mann/frau andere TCM props verfuegbar
* @UI: tcm note (and others) use split view (with grab handle to resize) instead!
* BUG: in TCM lists (not preselected)

GCal
------------------------------------------------------------
* ! gcal sync: crash beim namen dropdown!
  - kein confirm mail default enabled wenn date in past
  - gesamten namen rendern, inkl nickname, da im kalender eher damit arbeiten + bild rendern!
* gcal sync: resync local appointments if there was no internet connection
* BUG: if create new appointment, then google gcal sync opens up, then simply close browser => app hangs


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


BIIIIG
------------------------------------------------------------
* (40) notiz maxerl 
    * bestimmte stellen markieren mit Xerln
    * bedeutung: schmerzbereiche, intime stellen, aufmerksamerregendes
* java help system: missuse as TCM help system
* use the yet existing 5E view; select element to highlight focus to work on

Luxury
------------------------------------------------------------
* in prefs einstellbar ob visible J/N: treatment goal, donation, category
* erinnerungsmail, kurz vorm treatment mail ausschicken (nur wenn client danach explizit fragt)
* schummler erstellen: vorbereitung und durchfuehrung (fenster lueften, wohnung zeigen, aufklaeren)
* fulltext search
* wenn treatment goal setzen, dann kein neustart erforderlich (gleich rendern)
* WYSIWYG text editor!
* doodle integration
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
* ad windows UI: dass tab content transparent ist, ist unter win schirch (wird weiss!); dont use JFrame but JWindow instead (jframe leads to ugly taskbar icon)
* ad windows install: installs the exe, registers in OS; it should be possible to pin it on the taskbar!!!; create desktop shortcut
* xml export (base64 encode image; dont need to think about import from XML, or do we?)
* encrypt DB with password
