# Afspraken voor AI-tools – app

De Flutter-app van ShiftMee: vrijwilligers stellen zich kandidaat voor shiften van een project. Schoolproject van twee studenten.

## Lees eerst

De backend-repo staat naast deze map:

- `../shiftmee-backend/docs/scope.md`: wat we bouwen en wat **niet**
- `../shiftmee-backend/docs/api.md`: endpoints en JSON
- `../shiftmee-backend/docs/class-diagram.md`: velden, en in deel 9 de klassen van de app
- de taak zelf: een GitHub-issue of een bestand in `docs/taken`

Vind je die map niet? Vraag de student om shiftmee-backend ernaast te clonen. Verzin geen endpoints of velden.

## Belangrijkste regel

Hou de app eenvoudig: vijf schermen, meer niet. Geen extra schermen, animaties of packages zonder het eerst te vragen. `http` en `image_picker` (foto kiezen) mogen.

## Structuur

In `lib/`:

- `models/`: klassen met `fromJson` en `toJson`, volgens `api.md`
- `services/`: alle API-oproepen; schermen doen nooit zelf een HTTP-verzoek
- `screens/`: één bestand per scherm
- `widgets/`: onderdelen die op meerdere plaatsen voorkomen

## Code

- Code, namen en commits in het Engels; teksten in de app in het Nederlands.
- Het adres van de gateway staat op één plaats en is instelbaar. Let op: vanuit een Android-emulator is `localhost` van de computer `10.0.2.2`.
- Zolang de backend niet klaar is, geven de services voorbeelddata terug in exact de vorm van `api.md`.
- Is `imageUrl` leeg? Toon dan een standaardafbeelding. Anders: adres van de gateway + `imageUrl`.
- Toon bij elk scherm dat data ophaalt: laden, fout en geen resultaten.

## Testen

Schrijf eerst de test, laat ze falen, schrijf dan de code.

- `models`: `fromJson` met de voorbeelden uit `api.md`, ook met lege (`null`) velden.
- `services`: met `MockClient` uit het `http`-package; juiste URL en header, en gedrag bij een foutcode.
- `screens`: widgettests voor laden, fout, geen resultaten en gewone inhoud. Bij kandidaturen ook het verschil tussen vrijwilliger en organisator.

De snelle tests en de volledige controle zijn hier hetzelfde. Een taak is klaar als dit slaagt (werkt zodra taak 01 klaar is):

```
dart format .
flutter analyze
flutter test
```

## Niet doen

- Geen tests uitschakelen of waarschuwingen verbergen.
- Geen sleutels of wachtwoorden committen, ook geen client secret van Google.
- De API niet aanpassen of omzeilen. Klopt er iets niet, meld het dan.
- Niet rechtstreeks op `main` werken.

## Werkwijze

Voor de student: `start-taak` begint of hervat een taak, `handover` draagt ze over. Beide staan in `.claude/skills`. In Claude Code typ je `/start-taak`, in OpenCode vermeld je `@start-taak`.

## Na elke taak

Leg kort uit wat de code doet en waarom, zodat de student het zelf kan uitleggen. Vul `../shiftmee-backend/docs/ai-gebruik.md` aan met één regel.
