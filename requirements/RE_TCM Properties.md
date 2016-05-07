
TODO
============================================================

* Go through 5E questions (online questionaire)
* See dropbox files
* Kondition? YY; Konstitution? YY


Ideas
============================================================

- ernaehrung: auch warm/kalt
- manche sachen im formular kann man nicht nur ja/nein beantworten, sondern auch "vielleicht"
- das mit meridian-auffaelligkeiten ist super die liste (kyo-jitsu)

Basic Properties
============================================================

Strings
------------------------------------------------------------

Key                 | Label                    | Lines | Description
------------------- | ------------------------ | ----- | -----------
MedicalHistory      | Krankengeschichte        |     3 | Genaue Beschreibung der Beschwerden, erstes Auftreten, Häu gkeit, Intensität, möglicher Auslöser (Stress, Ernährung, einschneidende Lebensänderungen), Operationen, Verletzungen
AdditionalTherapies | Zusaetzliche Therapien   |     1 |
Medicine            | Medikamente              |     1 | 
Expectations        | Ziele                    |     1 | Wünsche, Erwartungen, persönliche Ziele
Hobbies             | Hobbys                   |     1 | Für was kann ich mich begeistern?
TemperatureColdLocation(1) | Wo ist mir kalt?  |     1 | Zusaetzlich zu "FeelCold"
MenstruationTimes(2) | Zyklusdauer             |     1 | Intervall und Dauer

Structs
------------------------------------------------------------

Types:
* Auffaellige Meridian ( kyo: Bool, jitsu: Bool )

Key      | Type 
-------- | -------- 
Lungs    | Meridian  
LargeInt | Meridian 
...      | 
RenMai   | 
DuMai    | Meridian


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
              | Strong               | Kraeftig
              | Little               | Schwach
              | BloodDark            | Blut dunkel
              | BloodBright          | Blut hell, duenn
              | PMS                  | Vorzeichen davor/PMS
              | Pill                 | Pille, Hormonelle Verhuetung
              | Menopause            | Wechseljahre
              | Operations           | Operationen
Tongue        |                      | Zungendiagnose
              | Thick                | Dick
              | Thin                 | Duenn
              | Long                 | Lang
              | Short                | Kurz
              | Swollen              | Geschwollen
              | Red                  | Rot
              | Bright               | Hell, blass
              | YellowFilm           | gelber Belage
              | WhiteFilm            | weisser Belag
              | TeethImprints        | Zahnabdruecke
              | Dry                  | trocken
              | Wet                  | feucht
Pulse         |                      | Pulsdiagnose
              | Superficial          | oberflaechlich
              | Deep                 | tief
              | Fast                 | schnell
              | Slow                 | langsam
              | Full                 | voll
              | Empty                | leer
ChiLocation   |                      | Energiekonzentration, Chi Status
              | Top                  | oben
              | Bottom               | unten
              | Weak                 | leicht
              | Strong               | schwer
              | Outside              | nach aussen
              | Inside               | nach innen
BodyConception |                     | Koerperbild
              | TissueTight          | Gewebe fest
              | TissueSoft           | Gewebe weich
              | Muscular             | muskuloes
              | Gentle               | zart
              | Fat                  | massig
              | Slim                 | schlank
              | JointsStiff          | Gelenke steif
              | JointsFlexible       | Gelenke flexibel

