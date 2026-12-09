# iOS AirPlay-Empfänger: Integriertes Design

Datum: 24.09.2026
Status: Strategie genehmigt; diese Spezifikation wartet noch auf ihre Überprüfung. Implementierung und Hardware-Kompatibilität wurden bisher nicht verifiziert.

## Ziele und Vereinbarungen

Ziel ist es, ein iPhone oder iPad in einen AirPlay-Empfänger zu verwandeln. Der Funktionsumfang umfasst Screen-Mirroring (mit synchronisierter Audio- und Videowiedergabe), reinen Audioempfang sowie die Synchronisation mehrerer Empfänger mittels AirPlay 2. Nicht signierte IPA-Dateien werden über GitHub Actions erstellt. Eine Veröffentlichung im App Store ist nicht geplant; daher gibt es keine Einschränkungen hinsichtlich der verwendeten Programmiersprachen oder der Nutzung öffentlicher bzw. privater APIs. Der gewählte Ansatz – die Kombination portierter Komponenten aus UxPlay, Shairport Sync und NQPTP – wurde vom Nutzer bestätigt.

Die Erlaubnis zur Nutzung privater APIs setzt weder eine Jailbreak-Umgebung noch den Zugriff auf durch Apple eingeschränkte „Entitlements“ voraus. Das grundlegende Design geht von einer Anwendung aus, die vom Nutzer selbst signiert und auf einem Gerät ohne Jailbreak installiert wird. Die Zielumgebung beginnt bei iOS/iPadOS 16 auf einer arm64-Architektur. Dies sind initiale Implementierungsparameter, keine vom Nutzer vorgegebenen Anforderungen.

Der Begriff „alle“ bedeutet, dass keine der genannten Empfangsfunktionen weggelassen werden darf. Dies garantiert jedoch keine vollständige Kompatibilität mit sämtlichen Aspekten proprietärer Protokolle, jeder denkbaren Quellanwendung oder zukünftigen Betriebssystemversionen. Funktionen wie DRM-geschützte Videos, Fotostreaming, HLS-Videos, die Registrierung in der Home-App, AWDL-Konnektivität sowie verlustfreies Audio oder Mehrkanal-Audio müssen in einer Kompatibilitätsmatrix erfasst werden. Dabei ist klar zwischen nicht implementierten, nicht verifizierten, erfolgreich getesteten und eingeschränkt verfügbaren Funktionen zu unterscheiden. Keine der Funktionen darf ohne explizite Anpassung aus dem Projektumfang entfernt werden.

## Gewählter Ansatz und Alternativen

Gewählter Ansatz: Eine auf SwiftUI basierende Benutzeroberfläche, Objective-C++-Bridging, ein Empfangskern in C/C++ sowie native iOS-Wiedergabepipelines. Dies beinhaltet die Portierung des Videoempfangs aus UxPlay, des AirPlay 2-Audioempfangs aus Shairport Sync sowie die Integration der Zeitsynchronisationslogik von NQPTP in die Anwendung.

UxPlay allein unterstützt kein AirPlay 2-Multiroom-Audio. Wir werden keine gänzlich neuen Protokolle implementieren, da dies einen erheblichen Aufwand für die Überprüfung der Verbindungskompatibilität, Verschlüsselung und Synchronisation mit sich bringen würde. Alternativ ziehen wir in Betracht, Apples private (undokumentierte) Empfänger-Implementierung zu nutzen – vorausgesetzt, wir können die Existenz der erforderlichen Schnittstellen sowie die notwendigen Berechtigungen auf Geräteebene bestätigen.

## Umgang mit Herausforderungen bei der Machbarkeit

Die zugrunde liegende Implementierung von NQPTP erfordert exklusiven Zugriff auf die UDP-Ports 319 und 320. Berichten zufolge führt dies unter macOS zu Port-Konflikten. Auch wenn nicht zwangsläufig davon auszugehen ist, dass dasselbe Problem unter iOS auftritt, werden wir dies durch Tests von `bind`-Operationen, den Paketempfang sowie die Prüfung auf mögliche Konflikte mit bestehenden Systemdiensten auf einem signierten (provisionierten) physischen Gerät verifizieren. Ein einfaches Ändern der Ports auf andere Werte reicht nicht aus, um die Kompatibilitätsanforderungen der Senderseite zu erfüllen.

Diese Überprüfung – zusammen mit dem Abruf von Core-Audio-Ausgabe-Zeitstempeln und deren Zuordnung zur PTP-Zeit – bildet unseren ersten technischen Meilenstein. Sollte sich dieser Ansatz als nicht umsetzbar erweisen, werden wir alternative APIs zur Zeitsynchronisation auf Systemebene oder andere private Empfänger-Methoden untersuchen. Sollte es unmöglich sein, die geforderte Funktionalität mit einer Standard-Signierung zu erreichen, werden wir die notwendigen Einsatzbedingungen dokumentieren und auf die Angabe einer „AirPlay 2“-Unterstützung verzichten. Zudem werden wir die Lösung nicht einseitig durch ein Verfahren ersetzen, das einen externen Linux-Server voraussetzt. ## Komponenten

| Komponente | Aufgaben & Zuständigkeitsbereiche |
| --- | --- |
| ReceiverApp | Verwaltung von Empfangsstart/-stopp, Gerätename, Verbindungsstatus, PIN-Anzeige, Vollbildmodus, Lautstärke sowie Bereitstellung von Diagnoseprotokollen |
| ReceiverCoordinator | Abwicklung der Dienstidentifizierung, Kopplung (Pairing), Bekanntgabe der Fähigkeiten (Capability Advertisement) sowie Koordination von Verbindungsaufbau und -abbau |
| ProtocolAdapter | Initialisierung/Beendigung des zugrunde liegenden Codes als In-App-Bibliothek sowie Weiterleitung von Medien- und Zustandsereignissen bei klar definierter Verantwortlichkeit |
| MirrorCore | Sitzungsverwaltung (basierend auf UxPlay), Entschlüsselung sowie Empfang von Video- und gespiegelten Audiodaten |
| Audio2Core | Abwicklung der Kopplung (basierend auf Shairport Sync), Echtzeit- bzw. gepufferte Audiowiedergabe sowie Gruppensteuerung |
| ClockService | Zuordnung von PTP/NTP-basierter Zeit zu einer monoton steigenden Uhr; Benachrichtigung über Clock-IDs, Ablaufzeiten und Zeitdiskontinuitäten |
| VideoRenderer | Dekodierung, Anzeige und Verarbeitung von PTS für H.264 (sowie HEVC, sofern ausgehandelt) |
| AudioRenderer | Verwaltung der PCM-Ausgabe, Ermittlung der tatsächlichen Ausgabelatenz, Resampling, Driftkorrektur und Lautstärkeregelung |

Upstream-Strukturen dürfen nicht direkt für die Swift-Schicht zugänglich gemacht werden. Die Schnittstelle zur C-Ebene muss auf explizite Handles, Start-/Stopp-Funktionen, Konfigurationseinstellungen und Event-Callbacks beschränkt bleiben. Die Eigentümerschaft an einer verschlüsselten Sitzung darf während einer bestehenden Verbindung weder übertragen noch verändert werden.

## Integration von Discovery und Verbindung

Das System muss die Bonjour-Dienste `_airplay._tcp` und `_raop._tcp` nutzen. Eindeutige Kennungen und kryptografische Schlüssel müssen persistent gespeichert werden, um sicherzustellen, dass das Pairing auch bei einer Änderung des Empfängernamens erhalten bleibt. Ein Design, bei dem lediglich zwei unabhängige Upstream-Server unter derselben IP-Adresse gestartet werden, ist nicht zulässig. Die anfänglichen RTSP/HTTP-Aushandlungs- und Authentifizierungsprozesse müssen so analysiert werden, dass eine feste Zuordnung zwischen dem für die Verbindung zuständigen Backend und dem entsprechenden Service-Eintrag gewährleistet ist.

Das System muss – aus Sicht des Senders – sicherstellen, dass Video- und Audio-Fähigkeiten als einheitlicher Empfänger beworben werden können. Funktions-Flags (Feature-Bits) aus verschiedenen Backends dürfen nicht einfach per logischem ODER kombiniert werden; es dürfen nur solche Fähigkeiten beworben werden, die vollständig implementiert und funktionsfähig sind. Erforderliche Protokollintegrationen werden als dedizierte Patches verwaltet.

Die Systemzustände sind: Stopped (gestoppt), Starting (wird gestartet), Waiting (wartend), Pairing (Kopplung), Receiving (Empfang), Stopping (wird gestoppt) und Error (Fehler). Es ist jeweils nur eine Medienquelle zulässig; Versuche anderer Quellen, eine Wiedergabe zu starten, werden explizit abgelehnt. Verbindungen zur Gruppensteuerung von AirPlay 2 werden als Teil derselben Wiedergabesitzung verwaltet.

## Medien- und Zeitverarbeitung

Die Verarbeitungspipeline folgt diesem Ablauf: Empfang → Entschlüsselung → begrenzte Warteschlange (Bounded Queue) → Dekodierung → Umrechnung der übertragenen PTS auf die lokale Uhr → Wiedergabe. Die Videoverarbeitung erfolgt mittels VideoToolbox/AVFoundation, die Audioverarbeitung über Core Audio. Die Implementierung darf zur Laufzeit keine Abhängigkeiten von GStreamer (unter Linux), ALSA, systemd oder externen Daemons aufweisen. Upstream-Abhängigkeiten – insbesondere für Kryptografie, die Verarbeitung von plist-Dateien sowie die Dekodierung – werden für das iOS-Zielsystem statisch eingebunden.

Im Audiobereich erfasst das System nicht nur die Anzahl der Samples, sondern auch den tatsächlichen Ausgabe-Zeitstempel sowie die Latenz. Bestehende Puffer und Zeitstempel-Zuordnungen werden verworfen, wenn sich die Referenzuhr ändert, Suchvorgänge (Seek-Operationen) oder Pufferleerungen (Flushes) stattfinden, sich das Routing ändert oder Verbindungen getrennt werden. Videoverzögerungen werden durch das Verwerfen von Frames ausgeglichen; das System begrenzt zudem die Warteschlangengröße, um einen unkontrollierten Speicherverbrauch zu verhindern. Audioformate werden basierend auf dem Ergebnis der Aushandlung mit dem Sender sowie den Fähigkeiten des Ausgabegeräts festgelegt.

Der Thread für die Audiowiedergabe darf keine Netzwerk-I/O-Operationen, Protokollierungen (Logging) oder Speicherallokationen durchführen. Beim Herunterfahren stellt das System sicher, dass die folgenden Schritte in der festgelegten Reihenfolge ausgeführt werden: Beenden von Ankündigungen (Advertisements), Stoppen des Empfangs, Beenden der Verarbeitungsthreads, Leeren der Puffer sowie Freigabe der Wiedergaberessourcen. Diese Abfolge verhindert, dass nach dem Herunterfahren noch Referenzen auf bereits freigegebenen Speicher bestehen – etwa durch Callbacks, die andernfalls noch ausgelöst werden könnten.

## Betrieb unter iOS und Verwendung privater APIs

Die Implementierung unterstützt Berechtigungen für das lokale Netzwerk, die Ankündigung von Diensten via Bonjour sowie die Verwaltung von Audio-Sitzungen und deren Unterbrechungen. Die Videowiedergabe erfolgt primär im Vordergrund; die Audiowiedergabe im Hintergrund muss auf der tatsächlichen Hardware verifiziert werden. Das System garantiert kein kontinuierliches „Zuhören“ oder Warten, während die Anwendung angehalten ist.

Die Nutzung privater APIs ist in speziellen Adaptermodulen gekapselt, wobei zur Laufzeit die Betriebssystemversion sowie das Vorhandensein bestimmter Symbole überprüft werden. Es existiert eine Dokumentation zu den erforderlichen Berechtigungen (Entitlements), den unterstützten Signierungsmethoden sowie dem erwarteten Verhalten im Fehlerfall. Berechtigungen, die in einer `entitlements`-Datei definiert sind, gelten nicht automatisch als erteilt oder verfügbar.

Fehler werden in Kategorien unterteilt, etwa: verweigerte Berechtigungen, Port-Konflikte, Authentifizierungsfehler, inkompatible Formate, Ablauf der Referenzuhr oder Netzwerkänderungen. Die Benutzeroberfläche muss die Fehlerursache sowie Anweisungen für einen erneuten Versuch anzeigen. Protokolldaten (Logs) dürfen weder private Schlüssel noch entschlüsselte Medieninhalte enthalten.

## Build- und Distributionsartefakte

Für den Build-Prozess ist eine festgelegte Xcode-Umgebung auf den macOS-Runnern von GitHub Actions zu verwenden; dabei müssen Upstream-Commits sowie die Versionen bzw. Hashes der Abhängigkeiten fest definiert (gepinnt) sein. Erstellen Sie die Anwendung sowie deren statische Abhängigkeiten für die Architektur `iphoneos/arm64`. Erzeugen Sie eine `.ipa`-Datei (ein ZIP-Archiv), indem Sie das `.app`-Bundle – erstellt mit einer Build-Konfiguration, die keine Codesignierung erfordert – in eine Verzeichnisstruktur der Form `Payload/Receiver.app` einbetten. Der `exportArchive`-Prozess, der eine Codesignierung voraussetzt, ist hierfür nicht erforderlich.

Die Artefakte müssen die unsignierte IPA-Datei, Build-Protokolle, eine Liste der Commits aller verwendeten Abhängigkeiten, Lizenzen sowie Anleitungen für einen erneuten Build-Vorgang enthalten. Die ZIP-Struktur der IPA-Datei, die `Info.plist`, die Architektur und Plattform der ausführbaren Datei sowie eventuell fehlende Referenzen auf dynamische Bibliotheken müssen überprüft werden. Die erfolgreiche Erstellung der unsignierten IPA-Datei und deren erfolgreiche Installation auf einem physischen Gerät sind separat zu dokumentieren. Stellen Sie den Benutzern Anleitungen zur Verfügung, wie sie die Anwendung nachträglich signieren und auf ihren Geräten installieren können.

Integrieren Sie den Upstream-Quellcode so, dass dessen Änderungshistorie erhalten bleibt, und stellen Sie sicher, dass sämtliche Urheberrechtshinweise und Lizenzen gewahrt bleiben. Bewahren Sie alle für die Portierung erstellten Patches, den zugehörigen Quellcode sowie die Build-Konfigurationen im Repository auf.

## Überprüfungs- und Abschlusskriterien

1. Automatisierte Überprüfung: Diese muss den Umgang mit fehlerhaften RTSP-Streams, `plist`-Dateien oder Netzwerkpaketen, Grenzfälle bei Puffern (Buffer Boundaries), Zeitumrechnungen und Zeitdiskontinuitäten, Flush-Vorgänge sowie potenzielle Konflikte bei Stopp-/Neustart-Sequenzen abdecken. Soweit übertragbar, sollten auch die Upstream-Tests ausgeführt werden.
2. CI: Die CI-Pipeline muss in der Lage sein, die Anwendung und ihre Abhängigkeiten aus einem sauberen Checkout zu kompilieren und eine unsignierte IPA-Datei zu erstellen, die eine Inhaltsprüfung erfolgreich durchlaufen hat. 3. Geräte-Spiegelung (Device Mirroring): Überprüfen Sie für iPhone-, iPad- oder Mac-Quellgeräte folgende Aspekte: Verbindungsaufbau, Video-/Audioübertragung, Bildschirmdrehung, Verbindungsabbruch, Wiederverbindung sowie eine kontinuierliche Wiedergabe über 30 Minuten. Messen Sie den Versatz bei der Audio-Video-Synchronisation anhand von Testinhalten; das Ziel ist ein Versatz von maximal 100 ms.
4. AirPlay 2: Überprüfen Sie sowohl Echtzeit- als auch gepufferte Übertragungswege, die Beständigkeit der Kopplung, die Lautstärkeregelung sowie das Beitreten zu oder Verlassen von Gruppen. Spielen Sie dieselbe Audioquelle sowohl auf dem Zielgerät als auch auf einem bereits vorhandenen AirPlay 2-Empfänger ab. Das anfängliche Akzeptanzkriterium sieht vor, dass das 95. Perzentil der Differenz bei der Ausgabe (basierend auf einer gemeinsamen Aufzeichnung) 20 ms oder weniger betragen muss. (Hinweis: Dies ist ein Zielwert, kein endgültiges Messergebnis.)
5. Fehlerbehandlung: Es muss sichergestellt werden, dass das System nach Ereignissen wie WLAN-Verbindungsabbrüchen, Netzwerkwechseln, Änderungen am Ausgabepfad, verweigerten Berechtigungen, Wiedergabeunterbrechungen oder der Rückkehr der Anwendung in den Vordergrund ordnungsgemäß weiterfunktioniert.
6. Kompatibilitätsmatrix: Dokumentieren Sie die Quell- und Empfangsgeräte, Betriebssystemversionen, Anwendungen, Codecs, Anforderungen an Signaturen/Berechtigungen, Testdaten sowie die Ergebnisse. Kennzeichnen Sie zusätzliche Funktionen nur dann als „erfolgreich“, wenn sie tatsächlich verifiziert wurden.

Die Kompatibilität mit tatsächlicher Hardware lässt sich nicht allein durch die Build-Umgebung nachweisen. Sollten für Tests keine physischen Geräte zur Verfügung stehen, sind die Verifizierungsverfahren sowie alle nicht getesteten Punkte zu dokumentieren; in einem solchen Fall kann das System nicht als „vollständig funktionsfähig“ (fully feature-complete) betrachtet werden. Obwohl die Implementierung in Phasen erfolgt, reicht die bloße Fertigstellung der Spiegelungsfunktionalität (Mirroring) nicht aus, um die anfänglichen Anforderungen zu erfüllen.

## Abhängigkeiten und Implementierungsreihenfolge

Zunächst sind die Build-Infrastruktur einzurichten sowie PTP (Precision Time Protocol) und die Verifizierung von Audio-Zeitstempeln auf den Zielgeräten zu implementieren. Im nächsten Schritt wird der Upstream-Kern in eine Bibliothek überführt, die native Wiedergabe implementiert sowie Identifizierung, Authentifizierung und die Bekanntgabe von Gerätefähigkeiten (Capability Advertisement) integriert. Abschließend werden die Gruppensynchronisation und der Lebenszyklus der Geräte verifiziert. Eine detaillierte Aufschlüsselung der Aufgaben und Ausführungsschritte wird nach der Genehmigung dieser Spezifikationen im Implementierungsplan festgelegt. ## Recherchematerialien

- UxPlay: https://github.com/FDH2/UxPlay
- Shairport Sync: https://github.com/mikebrady/shairport-sync
- Von AirPlay 2 unterstützte Formate, Einschränkungen und PTP-Anforderungen: https://github.com/mikebrady/shairport-sync/blob/master/AIRPLAY2.md
- NQPTP und Time-Sharing-Schnittstelle: https://github.com/mikebrady/nqptp

Zugriff am: 24.09.2026. Da sich der `master`-Branch dieser Repositories ändern kann, muss der jeweils verwendete spezifische Commit für die Implementierung fixiert (festgelegt) werden.
