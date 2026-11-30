# Gezinsplanner voor Home Assistant

Een gezinsorganizer in de stijl van Homsy, gebouwd met alleen de ingebouwde onderdelen van Home Assistant: geen HACS, geen extra apps. Klusjes wisselen automatisch tussen twee personen, er is een weekmenu, een gedeeld prikbord, je krijgt boodschappenmeldingen bij de winkel en alles staat op één dashboard.

## Functies

| Onderdeel | Hoe |
|---|---|
| **Klusjes met rotatie** | Een Local To-do-lijst *Huishouden*. Als je een terugkerend klusje afvinkt, komt het opnieuw op de lijst voor de ander, met een nieuwe vervaldatum. |
| **Avondoverzicht** | Om 20:00 krijgt iedereen op zijn telefoon zijn eigen klusjes voor morgen (en de achterstallige) plus het menu van morgen. |
| **Weekmenu** | Een Local Calendar *Maaltijden*, met één afspraak voor de hele dag per gerecht. |
| **Prikbord** | Een Local To-do-lijst *Prikbord* voor gedeelde notities. |
| **Winkelmeldingen** | Als je een winkelzone binnenkomt, krijg je een melding met de open items, met een knop per winkel. |
| **Dashboard Gezin** | Vandaag (eten, klusjes, afval), prikbord, klusjes, weekagenda, weekmenu en boodschappen. |

## Installatie

1. **Lijsten en agenda aanmaken.** Ga naar *Instellingen → Apparaten & diensten → Integratie toevoegen*:
   - **Local To-do** → `Huishouden`
   - **Local To-do** → `Prikbord`
   - **Local Calendar** → `Maaltijden`
   - (voor de winkelmeldingen) een **Local To-do** per winkel, bijvoorbeeld `Albert Heijn`, `Lidl` of `Action`
2. **Zones** rond je winkels aanmaken (*Instellingen → Gebieden, labels & zones → Zones*).
3. **Automations.** Plak [`automations.yaml`](automations.yaml) in je `automations.yaml`, of zet ze één voor één in de UI (*Automatisering → Nieuw → ⋮ → Bewerken in YAML*, zonder het streepje vooraan).
4. **Dashboard.** Maak een leeg dashboard aan met URL `gezin-planner`, open daarna *⋮ → Bewerken → ⋮ → Raw-configuratie-editor* en plak daar [`dashboard.yaml`](dashboard.yaml).

### Aanpassen

- Vervang **Alex** en **Sam** overal door jullie eigen namen, ook in de regex-patronen `(Alex|Sam)`.
- Vervang `notify.mobile_app_telefoon_alex` / `_sam` en `device_tracker.telefoon_*` door jullie eigen Companion-app-entiteiten.
- In de automation *Boodschappenlijst per winkel* koppel je in de variabele `winkels` zonenamen aan lijsten. Gebruik daarbij precies dezelfde zonenamen als in HA.
- In het dashboard pas je de `calendar.*`-entiteiten en `person.*`-badges aan.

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

## Vereisten

- Home Assistant 2024.10 of nieuwer (vanwege de syntax `triggers:`/`actions:`, `todo.get_items` en `calendar.get_events`)
- Home Assistant Companion-app op de telefoons, voor de meldingen en de locatie

## Licentie

MIT
