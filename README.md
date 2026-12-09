# AirPlayReceiver_iOS

Eine App, die sich derzeit in der Entwicklung befindet und ein iPhone oder iPad in einen AirPlay-Empfänger verwandelt. Sie nutzt SwiftUI, Objective-C++ und UxPlay.

Zum jetzigen Zeitpunkt ist die Implementierung für den Empfang gespiegelter Streams bereits vorhanden, und die Build-Infrastruktur wurde eingerichtet. AirPlay-2-Multiroom-Audio ist noch nicht inplementiert.

# Erstellen einer unsignierten IPA-Datei

Führe den Workflow **Build unsigned iOS IPA** in GitHub Actions aus. Er unterstützt Pushes auf `main`- oder `feat/**`-Branches, Pull Requests sowie die manuelle Ausführung.
Sobald der Workflow erfolgreich abgeschlossen ist, kannst du **AirPlayReceiver-unsigned** aus den Build-Artefakten herunterladen. Für den Build sind weder Apple-Zertifikate noch Geheimnisse (Secrets) erforderlich.
Bitte beachte, dass die unsignierte IPA-Datei vom Benutzer neu signiert werden muss, bevor sie installiert werden kann.

Auf einem lokalen Mac:

```sh
brew install cmake xcodegen
bash scripts/build_ipa.sh
```

Das erstellte Artefakt befindet sich unter `build/artifacts/AirPlayReceiver-unsigned.ipa`.

## Enthaltene Implementierungen

- Die zentrale Empfangs-Engine von UxPlay, einschließlich Bonjour-Erkennung, PIN-Authentifizierung und dauerhafter Schlüsselspeicherung.
- Rendering von H.264-Sample-Buffern sowie Audio-Dekodierungs-Pipelines für ALAC, AAC und AAC-ELD.
- Start-/Stopp-Funktionalität, Vollbildanzeige, Behandlung von Audio-Unterbrechungen und diagnostische Protokollierung.
- Port-Diagnose für UDP 319/320 (unerlässlich für den Übergang zu AirPlay 2).
- Abhängigkeiten mit festgelegten Versionen/Hashes; Unterstützung für die arm64-Architektur, iOS und die Erstellung unsignierter IPA-Dateien.
- Integrationstests für die Kern-Engine unter Linux sowie iOS-Build- und Simulator-Tests unter macOS.

[Implementierungsstatus & nicht unterstützte Funktionen](docs/compatibility.md) / [Build & Tests auf dem Gerät](docs/development.md) / [Design](docs/superpowers/specs/2026-09-24-ios-airplay-receiver-design.md)

Lizenziert unter GPL-3.0-or-later. Die ursprünglichen Lizenzen und Urheberrechtshinweise des Quellprojekts wurden beibehalten. [Hinweise zu Drittanbieter-Komponenten](THIRD_PARTY_NOTICES.md)
