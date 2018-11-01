# Huidige peilingen
## Huidige implementatie
* Vastgesteld aantal opties
* Iedereen kan resultaat zien _na_ stemmen
* Stemmen zijn anoniem
* Er mag één keer gestemd worden
* Er mag op één optie gestemd worden

## Huidige model

### Peiling
* `id`
* `titel`
* `tekst`

### PeilingOptie
* `id`
* `peiling_id`
* `optie`
* `stemmen`

### PeilingStem
* `peiling_id`
* `uid`

# Nieuwe peilingen
## Eisen
### Must
* Aantal stemmen _instelbaar_
* Mogelijkheid om _instelbaar_ aantal opties voor te dragen
* Mogelijkheid om resultaat onzichtbaar te laten
* Mogelijkheid om resultaat uit te draaien naar csv

### Nice

* Opties bevatten bbcode
  * Titel + bbcode beschrijving (?)
* Mogelijke keuzes doorzoekbaar

### Niet nu
* Mogelijkheid om stem aan te passen
   * Dit breekt hoe peilingen nu werken, het zou de anonimiteit verwijderen.

## Vragen
* Kan iemand er voor kiezen om niet op alles te stemmen?
* Kan een optie verwijderd worden? Wat als er al op gestemd is?
* Tot op welk niveau is het bewerken van peilingen oké?

## Nieuwe Model (WIP)
### Peiling
* `id` _onveranderd_
* `titel` _onveranderd_
* `beschrijving` (of `tekst`) _hernoemd_
* `eigenaar`: `uid`. Mag titel + beschrijving veranderen.
* `mag_bewerken`: `bool`
* `resultaat_zichtbaar`: `bool`
* `aantal_voorstellen`: `int`. `0` is de default en betekend: mag niet voorstellen
* `aantal_stemmen`: `int`. `1` is de default

_Mogen alle opties aangepast worden door de eigenaar? Denk aan het veranderen van het aantal stemmen terwijl er al mensen hebben gestemd. Dit kan voor ingewikkelde situaties zorgen._

### PeilingOptie
* `id` _onveranderd_
* `peiling_id` _onveranderd_
* `titel` _hernoemd_
* `beschrijving`
* `stemmen` _onveranderd_
* `ingebracht_door`: `uid`

### PeilingStem
* `peiling_id`_onveranderd_
* `uid` _onveranderd_

