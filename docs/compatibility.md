# Kompatibilität und Implementierungsstatus

24. September 2026. Es wird unterschieden zwischen erfolgreichen Builds, dem Vorhandensein von Code und der erfolgreichen Wiedergabe auf tatsächlicher Hardware.

| Funktion | Aktueller Status | Für die Freigabe erforderliche Überprüfung |
| --- | --- | --- |
| UxPlay Core | Kern-Code (korrigierte Version) als statische Bibliothek kompiliert. Erfolgreiche Kompilierung unter Linux, RTSP-OPTIONS-Befehle und Neustart-Tests. | Pairing, SETUP-Prozess und Medienempfang von iOS-Geräten. |
| Bonjour | Beide Dienste werden über `NSNetService` bereitgestellt; Benachrichtigungen in der Benutzeroberfläche bei Fehlern während der Veröffentlichung sind implementiert. | Umgang mit Berechtigungen für das lokale Netzwerk (verweigert/erteilt); Anzeige verfügbarer Sender. |
| PIN & Schlüsselspeicher | Integration der PIN-Verarbeitung (aus dem Upstream-Projekt) mit dauerhafter Speicherung von Schlüsseln/registrierten Clients innerhalb der App. | Erstmalige PIN-Eingabe, nachfolgende Verbindungen und App-Neustarts. |
| H.264-Mirroring | Implementierung der Pipeline: Annex B → CoreMedia → `AVSampleBufferDisplayLayer`. | Bildschirmspiegelung, Bildrotation und 30-minütige kontinuierliche Wiedergabe auf iPhone, iPad und Mac. |
| HEVC | Dekodierungspfad vorhanden, aber die entsprechenden Funktions-Flags sind bis zur erfolgreichen Überprüfung deaktiviert. | Parameteranpassung und Wiedergabe auf kompatiblen Geräten. |
| ALAC/AAC/AAC-ELD | Implementierung der Pipeline: `AudioConverter` → `AVAudioEngine`. | Überprüfung der Akzeptanz von AAC-ELD-Cookies, Prüfung auf Audioaussetzer und Synchronisationsgenauigkeit. |
| A/V-Synchronisation | Lokale Zeit wird in Host-Zeit umgerechnet, um Zeitstempel für die Wiedergabe festzulegen. | Gemessene Abweichung innerhalb von 100 ms; Drift-Korrektur noch nicht implementiert. |
| PTP | Diagnosefunktion zur Überprüfung der exklusiven Bindung an die IPv4-UDP-Ports 319/320 implementiert. | Erfolgreiche Bindung auf tatsächlicher Hardware, Empfang von PTP-Paketen und Uhrensynchronisation. |
| AirPlay 2 Echtzeit-/gepuffertes Audio | **Nicht implementiert.** | Entfällt | Prüfung einer Portierung von Shairport Sync | Pairing, Steuerung der Verschlüsselung und Empfang beider Streams |
| AirPlay 2 Multiroom | **Nicht implementiert** | Synchronisation (entspricht NQPTP), präzises Ausgabe-Timing, Resampling sowie synchronisierte Wiedergabe mit anderen Empfängern |
| HLS / Fotos / DRM-geschützte Videos | Nicht implementiert / Nicht unterstützt | Untersuchung der jeweiligen Protokolle und erforderlichen Berechtigungen |
| Registrierung im Heimnetzwerk / AWDL / Mehrkanal-Audio | Nicht implementiert / Nicht unterstützt | Untersuchung der Anforderungen auf Senderseite sowie seitens iOS |
| Hintergrund-Audio | Implementierte Deklaration des Audio-Modus und Unterbrechung der Wiedergabe bei Störungen | Berücksichtigt Bildschirmsperren und die Rückkehr in den Vordergrund; eine kontinuierliche Audiowiedergabe im Hintergrund ist nicht garantiert |
| Unsignierte IPA-Datei | Implementierte Skripte zur Erstellung/Verifizierung sowie GitHub Actions | Erfolgreiche Ausführung von macOS-Jobs auf GitHub |

## Spezifische Implementierungsherausforderungen für AirPlay 2

UxPlay unterstützt kein AirPlay 2-Multiroom-Audio. In der Datei `AIRPLAY2.md` von Shairport Sync wird darauf hingewiesen, dass NQPTP die exklusive Nutzung der UDP-Ports 319 und 320 erfordert, was unter macOS zu Konflikten mit dem System führen kann. Die Kompatibilität unter iOS wurde bisher noch nicht untersucht. Eine erfolgreiche Bindung an diese Ports garantiert zudem nicht, dass die PTP-Kommunikation oder die Synchronisation ordnungsgemäß funktionieren.

Die Implementierung von Shairport Sync ist nicht als Bibliothek konzipiert, die in eine andere Anwendung eingebettet werden kann; sie setzt ein vollständiges Prozess-Lebenszyklus-Management, Signale, globale Konfigurationseinstellungen sowie einen gemeinsam genutzten Speicherbereich (Shared Memory) voraus, der von einem separaten NQPTP-Prozess verwendet wird. Bei aktiviertem AirPlay 2 kommen zudem Abhängigkeiten von FFmpeg, libgcrypt, libsodium, `pair_ap` und libconfig hinzu. Ein einfaches Umbenennen der `main()`-Funktion und deren Ausführung als Thread reicht nicht aus, um ein sicheres Beenden und einen erneuten Start unter iOS zu gewährleisten.

Zu den noch ausstehenden Implementierungsaufgaben gehören: die Isolierung prozessspezifischer Logik; die Handhabung von Authentifizierung und verschlüsselten Steuerverbindungen (einschließlich `pair_ap`); die Verwaltung von Echtzeit- bzw. gepufferten Streams; die Integration von NQPTP für die Zeitsynchronisation innerhalb der Anwendung; die Implementierung einer Drift-Korrektur auf Basis tatsächlicher Core Audio-Ausgabe-Zeitstempel (Timestamps); sowie die Vereinheitlichung der Dienstidentifizierung und -ankündigung mit UxPlay. Derzeit ist die Binärdatei nicht mit Shairport Sync oder NQPTP verknüpft.

## Format der Testdokumentation

Aufzeichnungen zu Tests auf physischen Geräten müssen folgende Angaben enthalten: sendendes Gerät/Betriebssystem, empfangendes Gerät/Betriebssystem, sendende Anwendung, Authentifizierungs-/Signaturmethode, Verbindungsmethode, verwendeter Codec, Ergebnis der PIN-Überprüfung, Wiedergabestabilität (über einen Zeitraum von 30 Minuten), A/V-Synchronisationsversatz, zeitliche Abweichung der Ausgabe im Vergleich zu anderen synchronisierten Geräten, Systemprotokolle sowie das Datum des Tests. Bisher liegen keine erfolgreichen Testergebnisse auf tatsächlicher Hardware vor.

Referenzen (Upstream):
- https://github.com/FDH2/UxPlay
- https://github.com/mikebrady/shairport-sync/blob/master/AIRPLAY2.md
- https://github.com/mikebrady/nqptp
