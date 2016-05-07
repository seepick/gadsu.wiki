
TODO
============================================================

* Go through 5E questions (online questionaire)
* See dropbox files

Ideas
============================================================

- ernaehrung: auch warm/kalt
- manche sachen im formular kann man nicht nur ja/nein beantworten, sondern auch "vielleicht"
- das mit meridian-auffaelligkeiten ist super die liste (kyo-jitsu)

Basic Properties
============================================================

Strings
------------------------------------------------------------

Key   | Label              | Lines | Description
----- | ------------------ | ----- | -----------
        | Krankengeschichte  |     3 | Genaue Beschreibung der Beschwerden, erstes Auftreten, Häu gkeit, Intensität, möglicher Auslöser (Stress, Ernährung, einschneidende Lebensänderungen), Operationen, Verletzungen
        | Zusaetzliche Therapien  |     1 |
        | Medikamente  |     1 | 
        | Ziele |     1 | Wünsche, Erwartungen, persönliche Ziele
        | Hobbys |     1 | Für was kann ich mich begeistern?
TemperatureColdLocation(1) | 1 | Wo ist mir meist kalt? 
MenstruationTimes(2) | 1 | Zyklusdauer: Intervall und Dauer

Structs
------------------------------------------------------------

Key      | Type 
-------- | -------- 
Lungs    | Meridian  
LargeInt | Meridian 
...      | 
RenMai   | 
DuMai    | Meridian

Meridian ( kyo: Bool, jitsu: Bool )


Enums
------------------------------------------------------------

Key           | Options              | Label        
------------- | -------------------- | -------------
Sleep         |                      | Schlafverhalten
              | NeedLess             | Brauche wenig Schlaf
              | NeedMuch             | Brauche viel Schlaf
              | ProblemsFallAsleep   | Probleme beim Einschlafen
              | ProblemsSleepThrough | Probleme beim Durchschlafen
              | TiredMorning         | Morgensmüdigkeit
              | TiredDuringDay       | Tagesmüdigkeit
Hungry        |                      | Essverhalten/Verdauung
              | AppetiteBig          | Viel Appetit
              | AppetiteLittle       | Wenig Appetit
              | DigestionSlow        | Verdauung träge
              | DigestionFast        | Verdauung schnell
              | StoolHard            | Stuhl geformt, hart
              | StoolSoft            | Stuhl ungeformt, weich
Taste         |                      | Geschmack
              | Sweet                | süß
              | Salty                | salzig
              | Sour                 | sauer
              | Hot                  | scharf
              | Bitter               | bitter
Temperature(1)|                      | Temperaturverhalten
              | FeelWarm             | Meist warm
              | FeelCold(1)          | Meist kalt
              | SweatEasily          | Schwitze leicht
              | SweatRarely          | Schwitze selten
              | SweatDuringNight     | Nachtschweiß
              | SweatWhenStressed    | Bei Stress
Menstruation(2)|                     | Zyklus
              |                      | Kraeftig
              |                      | Schwach
              |                      | Blut dunkel
              |                      | Blut hell, duenn
              |                      | Vorzeichen davor/PMS
              |                      | Pille, Hormonelle Verhuetung
              |                      | Wechseljahre
              |                      | Operationen
Tongue        |                      | Zungendiagnose
              |                      | Dick
              |                      | Duenn
              |                      | Lang
              |                      | Kurz
              |                      | Geschwollen
              |                      | Rot
              |                      | Hell, blass
              |                      | gelber Belage
              |                      | weisser Belag
              |                      | Zahnabdruecke
              |                      | trocken
              |                      | feucht
Pulse         |                      | Pulsdiagnose
              |                      | oberflaechlich
              |                      | tief
              |                      | schnell
              |                      | langsam
              |                      | voll
              |                      | leer
ChiLocation   |                      | Energiekonzentration, Chi Status
              |                      | oben
              |                      | unten
              |                      | leicht
              |                      | schwer
              |                      | nach aussen
              |                      | nach innen
BodyConception |                     | Koerperbild
              |                      | Gewebe fest
              |                      | Gewebe weich
              |                      | muskuloes
              |                      | zart
              |                      | massig
              |                      | schlank
              |                      | Gelenke steif
              |                      | Gelenke flexibel


Kondition? YY
Konstitution? YY
