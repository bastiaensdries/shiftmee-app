# Taak 01: Flutter-project en automatische controle

**Doel:** een lege maar werkende app die bij elke pull request automatisch gecontroleerd wordt. Er komen nog geen echte schermen in.

**Branch:** `chore/flutter-project`

## Wat er komt

1. Een Flutter-project in de root van deze repo, met projectnaam `shiftmee`, voor Android. Gebruik de stabiele Flutter-versie die op de computer van de student staat. Bestaande bestanden zoals `README.md` en `.gitattributes` blijven behouden.
2. De voorbeeldapp met de teller vervangen door één leeg startscherm met de naam ShiftMee.
3. De mappen uit `AGENTS.md`: `models`, `services`, `screens` en `widgets`.
4. `ApiClient` in `services/`, met enkel het adres van de gateway. Standaard `http://10.0.2.2:8083`, instelbaar met `--dart-define=API_URL=...`.
5. Tests: het startscherm toont de naam, en `ApiClient` gebruikt het juiste standaardadres.
6. `.github/workflows/controle.yml`. Vervang `<versie>` door de Flutter-versie van de student:

```yaml
name: Controle

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: controle-${{ github.ref }}
  cancel-in-progress: true

jobs:
  controle:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: <versie>
          cache: true
      - run: flutter pub get
      - name: Opmaak
        run: dart format --output=none --set-exit-if-changed .
      - name: Fouten en waarschuwingen
        run: flutter analyze
      - name: Tests
        run: flutter test
```

## Niet doen

- Geen login, lijsten of andere schermen.
- Geen packages toevoegen, ook geen state management.

## Klaar als

- [ ] `dart format .`, `flutter analyze` en `flutter test` slagen
- [ ] De app start op in een emulator
- [ ] De controle op GitHub is groen
- [ ] De student kan uitleggen wat `main.dart`, `pubspec.yaml` en de workflow doen
