<img src="icon.png" alt="" width="96">

# Guckliste für iPhone

Eine schlichte Timeline der Filme und Serien, die du gesehen hast. Ohne Bewertungen,
ohne Anmeldung.

Hier liegen nur die fertigen iOS-Builds und die Source für **LiveContainer** und
**SideStore**. Der Quellcode der App ist nicht öffentlich.

## Installieren

Voraussetzung: iOS 15 oder neuer und ein eingerichtetes
[LiveContainer](https://github.com/LiveContainer/LiveContainer) (ab 3.7.0) oder
[SideStore](https://sidestore.io).

1. Diese Source hinzufügen:

   ```
   https://raw.githubusercontent.com/Todt40/Guckliste-Releases/main/apps.json
   ```

   Für LiveContainer kannst du stattdessen auch diesen Link in Safari öffnen:

   ```
   livecontainer://sources?url=https://raw.githubusercontent.com/Todt40/Guckliste-Releases/main/apps.json
   ```

2. Die App in der Source auswählen und installieren.

Alternativ lässt sich die `.ipa` von Hand unter
[Releases](https://github.com/Todt40/Guckliste-Releases/releases) herunterladen. Sie ist
unsigniert und läuft deshalb nur über LiveContainer, SideStore oder ähnliche Programme.

## Welche App?

| App | Wofür |
|---|---|
| **Guckliste** | die normale App |
| **Guckliste Dev** | Testversion mit eigenen Daten, kann Fehler enthalten |

Beide lassen sich nebeneinander installieren. Eine App taucht in der Source auf, sobald
ihre erste Version veröffentlicht ist.

## Deine Daten

Deine Einträge liegen nur auf dem Gerät. Wird die App oder LiveContainer gelöscht, sind sie
weg. Deshalb:

- In der App unter Einstellungen → „Automatische Sicherung“ einen Ordner wählen, z. B. in
  iCloud Drive.
- Vor einem Update zusätzlich „Sicherung exportieren“.
- Zurückholen geht mit „Sicherung importieren“.

Öffnet sich der Datei-Dialog nicht: in LiveContainer in den Einstellungen der App
„Fix File Picker“ einschalten.

## Über dieses Repo

`apps.json`, `icon.png` und die Releases werden automatisch erzeugt. Bitte nicht von Hand
ändern, der nächste Build überschreibt es.
