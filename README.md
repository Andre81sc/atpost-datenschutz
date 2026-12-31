# Datenschutzerklärung für die App „A.T. Postfach"

Stand: 31. Dezember 2026

## Kurzfassung

A.T. Postfach sammelt keine Daten. Der Entwickler der App erhält, speichert und sieht keinerlei Daten von dir. Es gibt kein Tracking, keine Werbung, keine Analyse-Dienste und keine Weitergabe an Dritte. Alle Inhalte liegen ausschließlich auf deinem Gerät und auf dem Server, den dein Arbeitgeber betreibt oder beauftragt hat.

## Wer ist verantwortlich?

Anbieter der App:

Andre Schmidt\
Potsdamer Straße 3\
59192 Bergkamen\
E-Mail: entwickler@sternenwald.eu

Für die Dokumente auf dem Server (Tätigkeitsnachweise, Lohnabrechnungen) ist dein **Arbeitgeber** verantwortlich — er wählt und betreibt den Server und legt die Dokumente dort ab. Fragen zu diesen Inhalten und zu deinen Rechten daran (Auskunft, Berichtigung, Löschung nach DSGVO) richtest du an ihn.

## Was die App macht

A.T. Postfach ist eine App für Mitarbeiter in der persönlichen Assistenz. Sie ruft Tätigkeitsnachweise und Lohnabrechnungen von einem WebDAV-Server ab, den der Arbeitgeber eingerichtet hat, ermöglicht das digitale Unterschreiben und überträgt die unterschriebene Version auf denselben Server zurück.

## Welche Daten wo liegen

### Auf deinem Gerät (lokal)

- **Zugangsdaten zum Server:** Die Server-Adresse, der Benutzername und die Ordner-Pfade werden in den App-Einstellungen auf dem Gerät gespeichert. Das **Passwort** wird ausschließlich im iOS-Schlüsselbund (Keychain) abgelegt — dem vom Betriebssystem verschlüsselten Speicher für Geheimnisse. Es wird nie im Klartext in Einstellungsdateien geschrieben.
- **Einstellungs-PIN:** Der PIN, der die Server-Konfiguration schützt, wird nicht im Klartext gespeichert, sondern nur als gesalzener, mehrfach berechneter Prüfwert im iOS-Schlüsselbund.
- **Gespeicherte Unterschrift (freiwillig):** Nur wenn du „Unterschrift merken" einschaltest, legt die App das Bild deiner Unterschrift im iOS-Schlüsselbund ab, zusammen mit deinem Benutzernamen und der Server-Adresse. Sie bleibt auf diesem Gerät und wird nicht in iCloud gesichert. Meldet sich eine andere Person an, löscht die App sie.
- **Stand der Dokumente:** Damit die App neue und geänderte Dokumente erkennt, merkt sie sich Prüfwerte, Änderungszeiten und ob ein Dokument beanstandet ist. Namen und Inhalte der Dokumente werden dabei nicht gespeichert.
- **Diagnose-Protokoll:** Die App führt ein technisches Protokoll der Server-Zugriffe (Zeitpunkt, Methode, Pfad, Status-Code). Passwörter stehen darin nie. Es liegt nur im Arbeitsspeicher, ist nach dem Beenden der App weg und verlässt das Gerät nicht.
- **Angezeigte Dokumente** werden zum Anzeigen geladen und nicht dauerhaft auf dem Gerät gespeichert. Beim Teilen entsteht kurzzeitig eine Datei, die danach wieder gelöscht wird.

Die App-Einstellungen (Server-Adresse, Benutzername, Ordner-Pfade und der Stand der Dokumente) können Teil deiner Geräte-Sicherung sein. Passwort, PIN und Unterschrift ziehen nicht auf ein anderes Gerät um.

Ältere Versionen der App speicherten den PIN als einfachen Prüfwert (SHA-256) und das Diagnose-Protokoll in den App-Einstellungen. Nach dem Update löscht die App das alte Protokoll. Den PIN stellt sie um, sobald er das nächste Mal richtig eingegeben wird.

### Auf dem Server deines Arbeitgebers

- Tätigkeitsnachweise und Lohnabrechnungen, die dein Arbeitgeber dort ablegt.
- Von dir unterschriebene Tätigkeitsnachweise (PDF mit deiner gezeichneten Unterschrift).
- Von dir verfasste Beanstandungs-Notizen.

Welcher Server das ist, entscheidet allein dein Arbeitgeber (zum Beispiel eine eigene Synology-NAS, eine Nextcloud- oder ownCloud-Instanz oder ein anderer WebDAV-Speicher). Der Entwickler der App hat darauf keinen Zugriff.

### Beim Entwickler

Nichts. Es existiert kein Server des Entwicklers, an den die App Daten senden könnte.

## Datenübertragung

Die App kommuniziert ausschließlich mit dem vom Arbeitgeber konfigurierten Server und ausschließlich verschlüsselt über HTTPS. Unverschlüsselte Verbindungen (http) lehnt die App ab. Von sich aus überträgt die App nichts an andere Empfänger. Teilst du ein Dokument über das Teilen-Menü, geht es an die App oder Person, die du dort auswählst.

## Kein Tracking, keine Analyse, keine Werbung

Die App enthält keine Tracking- oder Analyse-Werkzeuge, keine Werbe-Netzwerke und keine Software-Bausteine von Drittanbietern, die Daten erheben. Es werden keine Nutzungsstatistiken erhoben — auch nicht anonymisiert.

## Hintergrund-Aktualisierung und Mitteilungen

Auf Wunsch prüft die App in Abständen im Hintergrund, ob neue Dokumente auf dem Server liegen, und zeigt dann eine lokale Mitteilung an. Dafür wird ausschließlich der konfigurierte Server kontaktiert. Push-Dienste des Entwicklers oder Dritter kommen nicht zum Einsatz; die Mitteilungen werden lokal auf dem Gerät erzeugt.

## Löschen deiner Daten

- **„Abmelden und Passwort löschen"** (Einstellungen) entfernt das gespeicherte Passwort, das Diagnose-Protokoll und den gemerkten Stand neuer und geänderter Dokumente vom Gerät.
- **Gespeicherte Unterschrift:** Du kannst sie jederzeit in den Einstellungen im Bereich „Unterschrift" löschen, ohne PIN.
- **„Konfiguration komplett entfernen"** (Einstellungen) löscht zusätzlich Server-Adresse, Benutzername, Ordner-Pfade, die gespeicherte Unterschrift und den übrigen lokalen Bearbeitungsstand — etwa vor einem Gerätewechsel. Der Einstellungs-PIN bleibt erhalten.
- Das **Deinstallieren der App** entfernt die App-Einstellungen vom Gerät. Einträge im Schlüsselbund (Passwort, PIN, Unterschrift) können auf dem Gerät bleiben. Wird die App dort neu installiert, löscht sie diese beim ersten Start. Vor der Weitergabe des Geräts sollte deshalb „Konfiguration komplett entfernen" benutzt werden.
- Für das Löschen von Dokumenten **auf dem Server** ist dein Arbeitgeber zuständig.

## Berechtigungen der App

Die App fragt nur eine iOS-Berechtigung an: **Mitteilungen** (optional, nur wenn du Benachrichtigungen einschaltest). Kein Zugriff auf Kamera, Mikrofon, Standort, Kontakte oder Fotos.

## Änderungen dieser Erklärung

Bei Funktionsänderungen der App wird diese Erklärung angepasst. Die jeweils aktuelle Fassung ist unter der in der App-Store-Beschreibung angegebenen Datenschutz-URL abrufbar.

## Fragen

Fragen zur App und zu dieser Erklärung: entwickler@sternenwald.eu\
Fragen zu den Dokumenten und deinen Beschäftigungsdaten: dein Arbeitgeber.

## Support und Kontakt

Fragen, Probleme oder Verbesserungswünsche zur App „A.T. Postfach":

- **E-Mail:** entwickler@sternenwald.eu — Antwort in der Regel innerhalb weniger Tage, auf Deutsch.
- **Eingebaute Hilfe:** Die App enthält unter Einstellungen → „Hilfe & Anleitung" eine ausführliche Anleitung für Mitarbeiter und Arbeitgeber, inklusive Einrichtung und häufiger Fragen.
- Bitte bei Fehlerberichten kurz beschreiben, was zuletzt getan wurde und welche Meldung die App angezeigt hat. Keine Passwörter oder persönlichen Dokumente mitschicken.
