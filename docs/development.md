# Erstellung und Verifizierung

## macOS / iOS

Verwenden Sie Xcode 16.4, CMake, Python 3.12 (oder höher) sowie XcodeGen 2.42 (oder höher).
Wählen Sie für GitHub Actions explizit `macos-15` mit Xcode 16.4 aus.

```sh
brew install cmake xcodegen
export DEVELOPER_DIR=/Applications/Xcode_16.4.app/Contents/Developer
bash scripts/build_ipa.sh
bash scripts/test_simulator.sh
```

Nicht signierte IPA-Datei: `build/artifacts/AirPlayReceiver-unsigned.ipa`.
Das ZIP-Archiv enthält `Payload/Receiver.app` und keinerlei Signaturinformationen oder Provisioning-Profile.
Für eine Installation müssen Sie eine gültige Signatur sowie ein passendes Provisioning-Profil hinzufügen.
Um die Anwendung über Xcode auf einem physischen Gerät auszuführen, öffnen Sie das generierte Projekt und konfigurieren Sie eine eigene Bundle-ID, ein Team sowie die Signatur-Einstellungen.
Passen Sie die Projektvorgaben an – setzen Sie `CODE_SIGNING_ALLOWED=NO` und `CODE_SIGNING_REQUIRED=NO` –, um die Ausführung auf einem Gerät zu ermöglichen.

Die Datei `project.yml` dient als maßgebliche Projektdefinition. Die generierte `xcodeproj`-Datei sollte nicht in das Repository eingecheckt werden.
Abhängigkeiten befinden sich unter `.deps/src`, während statische Bibliotheken für spezifische SDKs in `.deps/iphoneos` bzw. `.deps/iphonesimulator` zu finden sind.
Binden Sie keine Desktop-spezifischen Komponenten – wie etwa GStreamer, ALSA oder die über Homebrew installierte Version von OpenSSL – in die iOS-Anwendung ein.
Entpacken Sie Quellcode-Archive erst, nachdem Sie deren SHA-256-Prüfsummen verifiziert haben.

## Verifizierung unter Linux

```sh
python3 scripts/fetch_dependencies.py
cmake -S . -B build/tests -DRECEIVER_BUILD_UPSTREAM=ON
cmake --build build/tests --parallel 4
ctest --test-dir build/tests --output-on-failure
python3 -m unittest discover -s Tests -p 'test_*.py'
```

Erfordert einen C/C++-Compiler auf Systemebene, CMake sowie die Entwicklungs-Header für OpenSSL. Da die Port-/RTSP-Tests von CTest in isolierten Umgebungen (Sandboxes), in denen der Zugriff auf Sockets untersagt ist, fehlschlagen, müssen diese Tests in einer Umgebung ausgeführt werden, in der lokale UDP/TCP-Kommunikation zulässig ist.

`upstream_tests` startet eine echte Instanz von UxPlay und überprüft den erfolgreichen Austausch von RTSP-OPTIONS-Nachrichten sowie den Neustart des Empfängers über eine Loopback-TCP-Verbindung. Lediglich der Erkennungsdienst (Discovery Service) wird durch ein test-spezifisches Backend ersetzt, um sicherzustellen, dass kein Test-Empfänger im LAN bekannt gegeben wird.

## Priorisierte Tests auf physischer Hardware

1. Die Anwendung neu signieren und installieren, anschließend den Empfangsvorgang einleiten. Die Berechtigung für den Zugriff auf das lokale Netzwerk erteilen.
2. Überprüfen, ob der Name des Empfängers auf einem mit demselben WLAN verbundenen Sendergerät erscheint; die PIN-Authentifizierung sowie die Video- und Audiowiedergabe testen.
3. Folgende Szenarien testen: Anhalten und Neustarten, Bildschirmdrehung, Trennung der WLAN-Verbindung, Wechsel der Audioausgabe sowie Bildschirmsperre.
4. Die Funktion „Diagnose AirPlay 2 Sync Ports“ ausführen und die Ergebnisse zusammen mit Details zum Gerät, Betriebssystem und den Signierungsbedingungen protokollieren.
5. Die Erkenntnisse in `docs/compatibility.md` dokumentieren. Es ist zu beachten, dass eine erfolgreiche Port-Überprüfung nicht zwangsläufig eine erfolgreiche AirPlay-2-Wiedergabe bedeutet.

Zeitstempel der Audiowiedergabe und PTS-Werte (Presentation Time Stamps) von Videos müssen sich auf dieselbe Host-Uhrzeit beziehen. Die Warteschlangenbegrenzungen sind auf 4 Access Units für Video, 96 Pakete für eingehendes Audio und 96 Puffer für geplantes Audio festgelegt. Um eine unkontrollierte Datenansammlung bei hoher Last zu vermeiden, dürfen Daten nicht unbegrenzt gepuffert werden. Beim Anhalten oder Starten muss die „Generation Number“ aktualisiert und alle Warteschlangen aus früheren Generationen müssen verworfen werden. Neue Empfangsanfragen dürfen erst angenommen werden, wenn der Upstream-Thread vollständig beendet wurde.

## Einschränkungen

Der Upstream-Quellcode enthält noch Aufrufe von `assert` und `exit`. Überprüfungen der Robustheit sowie Fuzzing-Tests für sämtliche Netzwerkeingaben wurden noch nicht abgeschlossen. Bestimmte Aspekte – wie Netzwerkberechtigungen, AAC-ELD-Cookies, Betrieb im Hintergrund sowie die Synchronisierung der Audioausgabe in mehreren Räumen – lassen sich nicht allein mithilfe von Simulatoren abschließend validieren.
