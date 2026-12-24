# KameraLink

KameraLink ist eine deutschsprachige Android-App für die **ABUS Akku-Cam PPIC90010** mit separater Mini-Basisstation. Für Livebild und Archiv genügt das lokale WLAN. Ein Internetzugang ist dafür nicht erforderlich.

**[KameraLink 1.2.0 für Android herunterladen](https://github.com/ShakieVan/KameraLink/releases/download/v1.2.0/KameraLink-1.2.0.apk)**

[Versionshinweise](https://github.com/ShakieVan/KameraLink/releases/tag/v1.2.0) · [SHA-256-Prüfsumme](https://github.com/ShakieVan/KameraLink/releases/download/v1.2.0/KameraLink-1.2.0.apk.sha256)

## Voraussetzungen

- Ein Android-Smartphone ab Android 10 mit kompatibler ARM-Architektur
- Eine PPIC90010 mit Mini-Basisstation und für Aufnahmen eine microSD-Karte
- Ein eigenes 2,4-GHz-WLAN, zum Beispiel über einen Reiserouter
- Die Gerätebibliothek aus einer eigenen Installation oder der unveränderten APK von **App2Cam Plus 3.1.64**. Sie ist separat erforderlich.

## Installation

1. Lade die Datei **KameraLink-1.2.0.apk** auf dein Handy und öffne sie. Bei einem Update installiere sie direkt über die vorhandene Version. Eine Deinstallation löscht die in KameraLink gespeicherten Zugänge und die lokale Bibliothekskopie.
2. Öffne KameraLink. Wenn die Gerätebibliothek fehlt, wähle unter „Einstellungen → App & Bibliothek“ die Option „Bibliothek lokal behalten“ oder „Bibliothek aus APK importieren“.
3. Ist die Basis schon im WLAN eingerichtet, wähle „Vorhandene Basis verbinden“ oder übertrage den Zugang von deinem bisherigen Handy. Für den Handywechsel ist kein Werksreset nötig.

## App-Updates ab 1.2.0

Nach der Installation von 1.2.0 findest du künftige Versionen unter **Einstellungen → App-Updates**. Wenn ein Update bereitsteht, erscheint auf der Startseite „Einstellungen · Update“.

Beim Öffnen der App prüft KameraLink standardmäßig höchstens alle 24 Stunden auf GitHub, ob eine neue Version verfügbar ist. Die automatische Suche nutzt nur eine ungetaktete Internetverbindung. Du kannst sie ausschalten und bei Bedarf selbst auf „Nach Updates suchen“ tippen. Livebild und Archiv funktionieren weiterhin im lokalen WLAN ohne Internet.

Tippe bei einer neuen Version auf „Herunterladen“. KameraLink prüft die APK einschließlich Prüfsumme und Signatur. Erlaube bei Bedarf in Android die Installation aus dieser Quelle. Kehre dann zu KameraLink zurück, tippe auf „Installieren“ und bestätige das Update in Android.

## Handywechsel mit zwei QR-Codes

Öffne auf beiden Handys mit KameraLink ab 1.1.0 „Einstellungen → Einrichtung & Handywechsel → Handywechsel“. Du hast zehn Minuten Zeit.

1. Wähle auf dem **neuen Handy** „Zugang empfangen“.
2. Wähle auf dem **bisherigen Handy** „Zugang senden“ und scanne den Empfangscode des neuen Handys. Vergleiche die Prüfnummern auf beiden Displays. Erstelle das verschlüsselte Profil nur bei Übereinstimmung.
3. Tippe auf dem **neuen Handy** auf „Profilcode scannen“. Scanne den Code des bisherigen Handys und vergleiche erneut die Prüfnummern. Bestätige erst dann die Übernahme.

Die App überträgt das WLAN-Profil, die Verbindungsautomatik, die Geräte-ID und den Sicherheitscode. Admin-Kennwort, Aufnahmen und Bibliothekskopie werden nicht übertragen. Beim Ersetzen eines bestehenden Zugangs derselben Basis wird das auf dem Zielgerät gemerkte Admin-Kennwort entfernt.

## Weitere Funktionen

- Livebild und Videowiedergabe im Querformat mit Zoom
- Aufzeichnungsarchiv mit Datumsfilter und lokalem Download
- Scharf- und Unscharfschaltung, Akkustand und Aufnahmestatus
- Einstellungen für Bewegungserkennung, Licht, Aufnahmezeit und Speicher
- Geführte Ersteinrichtung und Kopplung der Kamera mit der Basis

Die Kamera-Firmware bleibt unverändert. Eine zuverlässige Aufzeichnung bei komplett ausgeschaltetem WLAN ist für dieses Modell nicht zugesichert.

## Über dieses Projekt

KameraLink ist ein unabhängiges Projekt. Es wird von ABUS weder herausgegeben noch unterstützt. Diese Seite enthält die Anleitung und die öffentlichen Downloads.

Bitte veröffentliche in Fehlerberichten keine Gerätekennungen, Kennwörter, QR-Codes oder privaten Aufnahmen.
