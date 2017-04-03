
# Symptome Table

Key                 | Label                    | Tags 
------------------- | ------------------------ | -----
Pale                | Blass                    | erscheinungsbild, hautfarbe    
Tiredness           | Muedigkeit               | allg. befinden, energielevel

# Implementation Aspects

```kotlin
enum class SymptomGroup {
  Appearance,
  Pain
}

sealed class Symptom(val groups: List<SymptomGroup>) {

  val Pale = TcmPropSymptom(
    TcmProps.SkinBright,
    listOf(SymptomGroup.Appearance)
  )
  val Dysmenorrhoea = TcmPropSymptom(
    TcmProps.Dysmenorrhoea,
    listOf(SymptomGroup.Pain)
  )

  class TcmPropSymptom(
    val tcmProp: TcmProp,
    groups: List<SymptomGroup>
  ) : Symptom(groups)
}

enum class Syndrome {
  HeartQiDeficit(
    meridian = StandardMeridian.He,
    symptoms = listOf(
      Symptom.Pale, Symptom.Tiredness
    )
  )
}

```

# Syndrome List

## Heart

Leitsymptome:

* palpitationen (herzklopfen)
* schlafstoerungen (mehrere TCM props zusammenfassen?)

### Qi Mangel

Symptome:

* blaesse
* muedigkeit
* mentale muedigkeit
* schwache
* palpitationen (v.a. nach leichter anstrengung schon)
* kurzatmigkeit
* starkes schwitzen (v.a. am tag)
* beschwerden schlimmer nach anstrengung / wenn muede ist

Puls:
* schwach
* leer
* evtl gross und leer
* evtl unregelmaessig

Zunge:
* blass
* geschwollen (zeigt feuchtigkeit an)
* laengsriss als zeichen einer schwachen konstitution



### Yang Mangel

### Ctd...

Blut Mangel, Yin Mangel


# Lunge

TODO

# Milz


# Leber

## Leber Qi Stau

Verdauung:
* appetit zu viel/wenig
* voellegefuehl
* blaehungen
* aufstossen
* sodbrennen
* breichreiz
* erbrechen
* magenschmerzen
* uebelkeit (vor allem morgends)
* stuhl:
    * unregelmaessig (hart-weich)
    * manchmal auch nur hart oder weich
    * wechselhafte verdauung (reagiert auf emotionen)

Meridian:
* spannung und schmerz im hypochondrium (zwerchfell)
* haeufiges seufzen (um zwerchfell zu entspannen)
* thorakales engegefuehl
* praesternales (hinterm brustbein) druckgefuehl
* PMS (brust angespannt)
* schulterschmerzen
* nackenschmerzen
* kopfschmerzen (scheitel)
* globusgefuehl im hals (steht was im hals, ohne dass weghusten kann = kleiner frosch im hals)

Menstruation: (normal: keine schmerzen, nur bissi ziehen, sich zurueckziehen wollen ok)
* zyklusunregelmaessigkeiten
* PMS
* dysmenorrhoe (regelkraempfe, vor oder am anfang)
* ziehen im unterbauch (vor der regel)
* emotionale schwankungen

Emotion:
* reizbarkeit
* aufbrausen
* zornesausbrueche
* starke gefuehlsschwankungen (launisch)
* frustration
* depression
* unterdrueckte gefuehle (v.a. zorn/frust)

Zunge:
* normal
* rote spitze
* roter rand

Puls:
* saitenfoermig
