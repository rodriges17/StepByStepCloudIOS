# Step by Step – native iPhone-App

**Deine Schritte. Dein Tempo.** Speichere Tanzfiguren und eigene Videos auf deinem iPhone und übe offline. Die native Swift-App setzt iOS 17 oder neuer voraus.

## Step by Step auf dem iPhone nutzen

Für die native App gibt es in diesem Repository einen vorbereiteten TestFlight-Workflow. Ein öffentlicher iPhone-Download ist hier nicht verfügbar. Du kannst Step by Step über Safari auf dem Home-Bildschirm installieren. [Installationsanleitung für die Web-App](https://rodriges17.github.io/StepByStepCloudPWA/anleitungen/installation.html)

## App und Funktionen

- Speichere mehrere Videos pro Figur sowie Beschreibung, Tags und Lernstand. Suche, Filter und Sortierung helfen dir, Figuren wiederzufinden.
- Importiere Videos aus Fotos und Dateien oder über die iOS-Teilen-Erweiterung. Neue Videos prüfst du in der Vorschau, bevor du die Figur speicherst.
- Übe mit Videowahl, Wiedergabetempo von 0,25× bis 1×, Hoch- und Querformat, Fit/Crop, 5 Sekunden zurück, Gesamtwiederholung und A–B-Schleife.
- SwiftUI, UIKit und AVFoundation bilden die native App unter [`ios/`](ios/). App und Teilen-Erweiterung nutzen einen gemeinsamen lokalen App-Group-Speicher.

## Auf macOS entwickeln und testen

Voraussetzungen sind Xcode mit einem iPhone-Simulator und XcodeGen.

```sh
brew install xcodegen
cd ios
xcodegen generate
open SalsaTrainer.xcodeproj
```

Wähle in Xcode das Scheme `SalsaTrainer` und einen iPhone-Simulator. Mit **Product → Test** startest du Unit- und UI-Tests.

Der [iOS-Build-Workflow](.github/workflows/ios.yml) führt diese Tests ebenfalls aus und erzeugt eine Simulator-App sowie ein unsigniertes Gerätearchiv. Beide Artefakte sind für Entwicklung und Prüfung bestimmt. Für die Installation über TestFlight braucht der [manuelle Workflow](.github/workflows/ios-testflight.yml) Apple-Signierungsdaten. Der Upload ist standardmässig deaktiviert. [Signierung und TestFlight einrichten](docs/IOS-SETUP.md#github-konfiguration-für-den-vorbereiteten-release-workflow)

## Weitere Varianten

- [Cloud-PWA für Browser und Startbildschirm](https://github.com/rodriges17/StepByStepCloudPWA)
- [Android-App mit Cloud-Speicher](https://github.com/rodriges17/StepByStepCloudAndroid)
- [Lokale PWA ohne Cloud-Speicher](https://github.com/rodriges17/StepByStepLocalPWA)
