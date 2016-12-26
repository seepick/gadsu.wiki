
# General

* in dem spiel hat man einen shiatsu **avatar** der durch (u.a.) behandlungen verbessert wird
    * avatar hat ein **level**, beginnend bei 1
    * ab bestimmte levels (10, 100, 1000, 10000, ...) wird andere **stufe** erreicht
        * zb: rotznase, schueler, student, profi, meister, gott
        * mit steigender stufe werden neue features freigeschalten
    * kastenzugehoerigkeit abhaengig von 5E werte
    * geschlechterzugehoerigkeit abhaengig von YY werte
* alles **endlos** nach oben per algorithmus aufstufen lassen
* manche werte steigen stetig (zb behandlungszeit)
* manche werte werden umverteilt (zb YY, 5E)
    * ergibt sich aus den globalen werten der klienten

## Luxury Thoughts

* mit dem avatar kann man was machen, zb gegen monster kaempfen gehen, damit es sich auch auszahlt in upzugraden
* dh nicht nur die werte/skills wachsen, sondern auch jedes achievement bringt einem IRGENDWAS, was wiederum den avatar besser macht (zb ausruestung/potions)

# Achievements

* abhaengig von geleisteter arbeit (behandlung, interaktion mit software/erfassen von daten) werden achievements vergeben
* achtung: achievements koennten auch wieder unterschritten werden

## Beispiele
 
* behandelte meridiane
* behandlungszeit
* anzahl behandlungen
* erstellte dynTreats/diagnosen (zb 100 hara diagnosen)
* element wert besser je nach wie oft meridian behandelt
    * zb viel blase behandeln, besserer wasser skill
* der "vieltipsler", anzahl an eingegebenen zeichen (hier wieder endlos stufe)
    * wird schwierig von wegen triggern dass neues achievement erreicht wurde (eher nur onSave, anstatt on key typed)

## Top

* zb wenn neue behandlung, und noch nie dagewesene dauer, dann popup mit animation und in achievements wo eintragen

# Visuals

* typisch wie in computerspiele halt...
* jedes achievement wird der progress (in %) auch als background colored rectangle angezeigt
* jedesmal wenn neues achievement erreicht
