# Gezinsplanner voor Home Assistant

Een gezinsorganizer, gebouwd met alleen de ingebouwde onderdelen van Home Assistant: geen HACS, geen extra apps. Klusjes wisselen automatisch tussen twee personen, er is een weekmenu, een gedeeld prikbord, je krijgt boodschappenmeldingen bij de winkel, je ziet hoe lang geleden terugkerende onderhoudsklussen zijn gedaan, je telt af naar verjaardagen en vakanties, en alles staat op één dashboard.

## Functies

| Onderdeel | Hoe |
|---|---|
| **Klusjes met rotatie** | Een Local To-do-lijst *Huishouden*. Als je een terugkerend klusje afvinkt, komt het opnieuw op de lijst voor de ander, met een nieuwe vervaldatum. |
| **Avondoverzicht** | Om 20:00 krijgt iedereen op zijn telefoon zijn eigen klusjes voor morgen (en de achterstallige) plus het menu van morgen. |
| **Weekmenu** | Een Local Calendar *Maaltijden*, met één afspraak voor de hele dag per gerecht. |
| **Prikbord** | Een Local To-do-lijst *Prikbord* voor gedeelde notities. |
| **Winkelmeldingen** | Als je een winkelzone binnenkomt, krijg je een melding met de open items, met een knop per winkel. |
| **Tijd sinds** | Per moment (olie verversen, tandarts, filters, vaccinaties …) een datum en een knop *Gedaan*. Je ziet hoeveel dagen geleden het was en wanneer het weer moet: 🟢 op tijd, 🟠 binnenkort, 🔴 te laat. |
| **Aftellen** | Dagen tot verjaardagen (met leeftijd), vakanties en mijlpalen uit de Local Calendars *Verjaardagen* en *Momenten*. |
| **Momentmeldingen** | Om 09:00: 7 dagen vooraf en op de dag zelf als iets weer moet, elke maandag wat te laat is, en verjaardagen/momenten een week, een dag en op de dag zelf. |
| **Dashboard Gezin** | Vandaag (eten, klusjes, afval), prikbord, klusjes, weekagenda, weekmenu en boodschappen. |

## Installatie

1. **Lijsten en agenda aanmaken.** Ga naar *Instellingen → Apparaten & diensten → Integratie toevoegen*:
   - **Local To-do** → `Huishouden`
   - **Local To-do** → `Prikbord`
   - **Local Calendar** → `Maaltijden`
   - (voor de winkelmeldingen) een **Local To-do** per winkel, bijvoorbeeld `Albert Heijn`, `Lidl` of `Action`
2. **Zones** rond je winkels aanmaken (*Instellingen → Gebieden, labels & zones → Zones*).
3. **Automations.** Plak [`automations.yaml`](automations.yaml) in je `automations.yaml`, of zet ze één voor één in de UI (*Automatisering → Nieuw → ⋮ → Bewerken in YAML*, zonder het streepje vooraan).
4. **Momenten & aftellen** (optioneel). Zet in `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   Kopieer [`packages/momenten.yaml`](packages/momenten.yaml) naar `/config/packages/`, maak twee **Local Calendars** aan (`Verjaardagen` en `Momenten`) en herstart Home Assistant. Helpers, sensoren en automations komen dan allemaal uit dit ene bestand.
5. **Dashboard.** Maak een leeg dashboard aan met URL `gezin-planner`, open daarna *⋮ → Bewerken → ⋮ → Raw-configuratie-editor* en plak daar [`dashboard.yaml`](dashboard.yaml).

### Aanpassen

- Vervang **Alex** en **Sam** overal door jullie eigen namen, ook in de regex-patronen `(Alex|Sam)`.
- Vervang `notify.mobile_app_telefoon_alex` / `_sam` en `device_tracker.telefoon_*` door jullie eigen Companion-app-entiteiten.
- In de automation *Boodschappenlijst per winkel* koppel je in de variabele `winkels` zonenamen aan lijsten. Gebruik daarbij precies dezelfde zonenamen als in HA.
- In het dashboard pas je de `calendar.*`-entiteiten en `person.*`-badges aan. Gebruik je het package Momenten niet, verwijder dan de secties *Tijd sinds* en *Aftellen*.
- In `packages/momenten.yaml` staan de meldingsontvangers in de variabele `ontvangers` van *Momenten: dagelijkse melding*.

## Gebruik

### Klusjes

| Titel | Omschrijving | Resultaat |
|---|---|---|
| `Stofzuigen (Alex)` | `Elke 7 dagen` | Na afvinken: `Stofzuigen (Sam)`, vervalt over 7 dagen |
| `Ramen lappen (Sam)` | `Elke 30 dagen, vast` | Blijft bij Sam, vervalt over 30 dagen |
| `Lamp kopen` | *(leeg)* | Eenmalig; blijft na afvinken gewoon afgevinkt staan |

Een klusje zonder naam gaat in het avondoverzicht naar beide personen.

### Maaltijden

Voeg in de agenda **Maaltijden** per dag een afspraak voor **de hele dag** toe, met het gerecht als titel. Dat kan via de knop in het blok *Weekmenu* op het dashboard. Met een tijdvak in plaats van een hele dag verschijnt het gerecht alleen tijdens dat uur bij *Vandaag*. Voor een vast gerecht, zoals elke vrijdag friet, zet je *Herhalen* op wekelijks.

### Tijd sinds

| Moment | Interval |
|---|---|
| Olie verversen auto | 365 dagen |
| Tandartscontrole | 182 dagen |
| Opzetborstels tandenborstel | 90 dagen |
| Ventilatie-/WTW-filter | 90 dagen |
| Vetfilter afzuigkap | 60 dagen |
| Onderhoud cv-ketel | 365 dagen |
| Rookmelders testen | 30 dagen |
| Koffiezetapparaat ontkalken | 90 dagen |
| Matras draaien | 90 dagen |
| Vaccinatie hond / kat | 365 dagen |
| Huisdieren ontwormen | 91 dagen |
| Vlooien- en tekenbehandeling | 30 dagen |

Dit zijn gangbare richtwaarden. Pas ze aan in de lijst `momenten` in het package, naar het advies van je garage, tandarts, dierenarts of de fabrikant. Tik op het dashboard op een knop als iets gedaan is: de datum gaat dan naar vandaag. Een eerdere datum vul je in onder *Laatst gedaan*. Zolang er geen datum is, staat een moment op ⚪ en krijg je er geen meldingen over.

Zelf een moment toevoegen of verwijderen gaat in vier plekken in `packages/momenten.yaml`: `input_datetime`, `input_button`, de lijst `momenten` en de trigger van *Momenten: gedaan*. Pas daarna de knoppen op het dashboard aan.

### Aftellen

- **Verjaardagen:** een afspraak voor de hele dag in de agenda *Verjaardagen*, *Herhalen* op jaarlijks. Zet het geboortejaar in de omschrijving (bijv. `1990`), dan zie je "wordt 36".
- **Vakanties en mijlpalen:** een afspraak in de agenda *Momenten*. Een vakantie over meerdere dagen staat tijdens de vakantie op "nu bezig".
- Je ziet alles in de komende 12 maanden; de lijst ververst elk half uur.

## Vereisten

- Home Assistant 2024.10 of nieuwer (vanwege de syntax `triggers:`/`actions:`, `todo.get_items` en `calendar.get_events`)
- Home Assistant Companion-app op de telefoons, voor de meldingen en de locatie

## Licentie

MIT
