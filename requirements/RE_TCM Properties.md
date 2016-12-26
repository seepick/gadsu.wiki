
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

OUTDATED!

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
Digestion         |                      | Geschmack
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
First Impression |                   | Erster Eindruck
              | SkinBright           | Haut hell
              | SkinDark             | Haut dunkel
              | VoiceQuiet           | Sprache leise
              | VoiceLoud            | Sprache laut
              | VoiceSlow            | Sprache langsam
              | VoiceQuick           | Sprache schnell
              | MovementSlow         | Bewegung langsam
              | MovementFast         | Bewegung schnell
              | RedSpots             | Rote Flecken
              | BehaveCalm           | Verhalten ruhig
              | BehaveNervous        | Verhalten nervös
ChiStatus     |                      | Energiekonzentration, Chi Status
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




TCM props from old myshiatsu app
------------------------------------------------------------


    enum class Family(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        SINGLE(1, "ledig"),
        RELATION(2, "partnerschaft"),
        MARRIED(3, "verheiratet"),
        DIVORCED(4, "geschieden"),
        WIDOW(5, "verwitwet"),
        UNKNOWN(99, "Unbekannt");

    enum class Happiness(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        HAPPY(1, "Gl\u00FCcklich"),
        UNHAPPY(2, "Ungl\u00FCcklich"),
        UNKNOWN(99, "Unbekannt");

    enum class Satisfaction(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        SATISFIED(1, "Zufrieden"),
        UNSATISFIED(2, "Unzufrieden"),
        UNKNOWN(99, "Unbekannt");

    enum class HairColor(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        BLACK(1, "Schwarz"),
        BROWN(2, "Braun"),
        BRUNETTE(3, "Br\u00FCnett"),
        BLONDE(4, "Blond"),
        RED(5, "Rot"),
        GRAY(6, "Grau"),
        WHITE(7, "Wei\u00DF"),
        UNKNOWN(99, "Unbekannt");


    enum class HairLength(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        LONG(1, "Lang"),
        MEDIUM(2, "Mittel"),
        SHORT(3, "Kurz"),
        UNKNOWN(99, "Unbekannt");

    enum class HairBody(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        MUCH(1, "Stark"),
        MEDIUM(2, "Mittel"),
        FEW(3, "Schwach"),
        UNKNOWN(99, "Unbekannt");


    enum class Skin(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        BRIGHT(1, "Hell"),
        DARK(2, "Dunkel"),
        UNKNOWN(99, "Unbekannt");


    enum class StarSign(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        ARIES(1, "Widder"), // 21.3. - 19.4.
        TAURUS(2, "Stier"), // 20.4. - 20.5.
        GEMINI(3, "Zwilling"), // 21.5. - 21.6.
        CANCER(4, "Krebs"), // 22.6. - 22.7.
        LEO(5, "L\u00F6we"), // 23.7. - 22.8.
        VIRGO(6, "Jungfrau"), // 23.8. - 22.9.
        LIBRA(7, "Waage"), // 23.9. - 23.10.
        SCORPIO(8, "Skorpion"), // 24.10. - 21.11.
        SAGITTARIUS(9, "Sch\u00FCtze"), // 22.11. - 21.12.
        CAPRICORN(10, "Steinbock"), // 22.12. - 19.1.
        AQUARIUS(11, "Wassermann"), // 20.1. - 18.2.
        PISCES(12, "Fisch"), // 19.2. - 20.3.
        UNKNOWN(99, "Unbekannt");


    enum class BodyScreen(override val order: Int, override val labelDE: String) : Ordered, Labeled {
        TISSUE_FIRM(1, "Gewebe fest"),
        TISSUE_LOOSE(2, "Gewebe weich"),
        MUSCULAR(3, "Muskul\u00F6s"),
        GENTLE(4, "Zart"),
        MASSIVE(5, "Massig"),
        SLIM(6, "Schlank"),
        JOINTS_STIFF(7, "Gelenke steif"),
        JOINTS_FLEXIBLE(8, "Gelenke flexibel"),
        UNKNOWN(99, "Unbekannt");
