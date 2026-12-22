# Afspraken voor AI-tools – app

De Flutter-app van ShiftMee: vrijwilligers stellen zich kandidaat voor shiften van een project. Schoolproject van twee studenten.

## Lees eerst

De backend-repo staat naast deze map:

- `../shiftmee-backend/docs/scope.md`: wat we bouwen en wat **niet**
- `../shiftmee-backend/docs/api.md`: endpoints en JSON
- `../shiftmee-backend/docs/class-diagram.md`: velden, en in deel 9 de klassen van de app
- het GitHub-issue waaraan je werkt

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

Een taak is klaar als dit slaagt (werkt zodra het Flutter-project er staat):

```
dart format .
flutter analyze
flutter test
```

## Niet doen

- Geen sleutels of wachtwoorden committen, ook geen client secret van Google.
- De API niet aanpassen of omzeilen. Klopt er iets niet, meld het dan.
- Niet rechtstreeks op `main` werken.

## Na elke taak

Leg kort uit wat de code doet en waarom, zodat de student het zelf kan uitleggen. Vul `../shiftmee-backend/docs/ai-gebruik.md` aan met één regel.
