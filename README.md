# Step by Step – lokale PWA und iPhone-App

**Deine Schritte. Dein Tempo.** Dieses Repository enthält zwei Varianten zum lokalen Speichern und Üben von Tanzfiguren. Beide arbeiten mit eigenen Videos und ohne Cloud-Konto.

| Variante | Status | Quellcode |
| --- | --- | --- |
| Lokale PWA | [Im Browser öffnen](https://rodriges17.github.io/StepByStepCloudIOS/) und optional installieren | [`pwa/`](pwa/) |
| Native iPhone-App | Swift-App ab iOS 17 mit Simulator-Build. Die Geräteverteilung über TestFlight ist vorbereitet. | [`ios/`](ios/) |

## Lokale PWA nutzen

Öffne die [lokale PWA](https://rodriges17.github.io/StepByStepCloudIOS/). Auf dem iPhone wählst du in Safari **Teilen → Zum Home-Bildschirm**, auf Android in Chrome **App installieren**. Installiere die Web-App vor dem Import, wenn du sie vom Startbildschirm aus verwenden willst.

- Speichere Figuren mit mehreren Videos, Beschreibung, Tags und Lernstand. Die App und lokal gespeicherte Videos sind nach der Einrichtung offline verfügbar.
- Übe mit Videowahl, Wiedergabetempo von 0,25× bis 1×, Fit/Crop, 5 Sekunden zurück, Gesamtwiederholung und A–B-Schleife.
- Speichere Figuren im App-Speicher oder in einem Geräteordner, sofern der Browser Ordnerzugriff unterstützt. Über ein Figuren-ZIP kannst du eine Figur mit der Cloud-PWA oder der Android-App austauschen. Ein vollständiges Backup sichert auch die persönlichen Lernstände. Beim Löschen der Website-Daten gehen Figuren im App-Speicher verloren.

### PWA entwickeln und testen

Die PWA ist statisch. Für die Entwicklung brauchst du Node.js 22 und Python 3.

```sh
npm ci
npm test
python3 -m http.server 4173
```

Öffne [localhost:4173/pwa/](http://localhost:4173/pwa/). Für Browser-Tests beendest du den manuellen Server und installierst die benötigten Browser mit `npx playwright install chrome webkit`. Erzeuge die beiden synthetischen MP4-Testvideos wie im [Pages-Workflow](.github/workflows/pwa.yml) und starte `npm run test:browser`. Der Workflow testet passende Änderungen und veröffentlicht die lokale PWA von `main` auf GitHub Pages.

## Native iPhone-App

Die App nutzt SwiftUI, UIKit und AVFoundation und speichert Figuren und Videos lokal. Sie unterstützt mehrere Videos pro Figur, Import aus Fotos und Dateien, eine iOS-Teilen-Erweiterung und einen Lernplayer mit variabler Geschwindigkeit und Wiederholung. Figuren-ZIP-Austausch und vollständige PWA-Backups werden von der Swift-App derzeit nicht unterstützt.

### Auf macOS entwickeln und testen

Voraussetzungen sind Xcode mit einem iPhone-Simulator und XcodeGen.

```sh
brew install xcodegen
cd ios
xcodegen generate
open SalsaTrainer.xcodeproj
```

Wähle in Xcode das Scheme `SalsaTrainer` und einen iPhone-Simulator. Mit **Product → Test** startest du Unit- und UI-Tests.

Der [iOS-Build-Workflow](.github/workflows/ios.yml) führt diese Tests ebenfalls aus und erzeugt eine Simulator-App sowie ein unsigniertes Gerätearchiv. Beide Artefakte sind für Entwicklung und Prüfung bestimmt. Für die Installation über TestFlight braucht der [manuelle Workflow](.github/workflows/ios-testflight.yml) Apple-Signierungsdaten. Der Upload ist standardmässig deaktiviert. [Signierung und TestFlight einrichten](docs/IOS-SETUP.md#github-konfiguration-für-den-vorbereiteten-release-workflow)

## Varianten mit Cloud-Speicher

- [Cloud-PWA für Browser und Startbildschirm](https://github.com/rodriges17/StepByStepCloudPWA)
- [Android-App mit Cloud-Speicher](https://github.com/rodriges17/StepByStepCloudAndroid)
