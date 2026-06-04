# Datenschutzerklärung für A.T. Post

Stand: 4. Juni 2026

## 1. Verantwortlicher

Andre Schmidt  
Potsdamer Straße 3  
59192 Bergkamen  
E-Mail: andre.schmidt.be@icloud.com

## 2. Allgemeines

A.T. Post (im Folgenden „die App") ist eine iOS-Anwendung für persönliche Assistenzkräfte. Sie ermöglicht den Empfang, das digitale Unterschreiben und die Rückgabe von Tätigkeitsnachweisen und Lohnabrechnungen über einen vom Nutzer selbst konfigurierten WebDAV-Server.

Die App speichert keine personenbezogenen Daten auf Servern des Entwicklers. Alle Daten werden ausschließlich lokal auf dem Gerät des Nutzers und auf dem vom Nutzer konfigurierten WebDAV-Server (beispielsweise eine eigene Synology NAS oder eine Nextcloud-Instanz) abgelegt. Wahl und Betrieb dieses Servers liegen vollständig beim Nutzer.

## 3. Verarbeitete Daten

### Lokal auf dem Gerät

Die App speichert lokal die WebDAV-Serveradresse, den Benutzernamen sowie das Passwort. Das Passwort wird verschlüsselt im iOS-Schlüsselbund abgelegt. Zusätzlich kann der Nutzer eine optionale Geräte-PIN zum App-Schutz vergeben; diese wird ausschließlich als SHA-256-Hash gespeichert. Der Hash liegt bewusst in den App-eigenen UserDefaults und nicht im Schlüsselbund, damit eine App-Deinstallation den PIN-Schutz vollständig zurücksetzt. Außerdem speichert die App eine Liste der bereits gesehenen Dokumente (Dateiname und Zeitstempel), den Verbindungsstatus sowie weitere App-Konfigurationseinstellungen.

### Auf dem WebDAV-Server des Nutzers

Dort liegen die vom Arbeitgeber bereitgestellten Tätigkeitsnachweise und Lohnabrechnungen sowie die vom Nutzer unterschriebenen Tätigkeitsnachweise. Die App stellt keine Verbindung zu Servern des Entwicklers oder Dritter her, sondern ausschließlich zu Apple-System-Diensten und zum konfigurierten WebDAV-Server.

## 4. Apple-Berechtigungen

Die App fordert nur Berechtigungen an, die für den jeweiligen Funktionsumfang notwendig sind.

**Hintergrundaktualisierung (Background App Refresh):** prüft periodisch, ob neue Tätigkeitsnachweise oder Lohnabrechnungen auf dem WebDAV-Server bereitliegen, und löst gegebenenfalls eine lokale Benachrichtigung aus.

**Mitteilungen (Local Notifications):** informieren über neu eingegangene Dokumente.

Es wird keine Telemetrie, keine Analyse-Software und kein Tracking eingesetzt.

## 5. TestFlight (während der Beta-Phase)

Wer die App über Apples TestFlight-Programm installiert, akzeptiert die Datenverarbeitung durch Apple im Rahmen von TestFlight. Dazu zählen unter anderem anonymisierte Absturzberichte und Nutzungsmetriken, die direkt an Apple gehen und dem Entwickler in App Store Connect angezeigt werden. Details regelt die Apple-Datenschutzerklärung.

## 6. Weitergabe an Dritte

Es findet keine Weitergabe personenbezogener Daten an Dritte statt — weder durch den Entwickler noch durch die App. Daten, die der Nutzer auf seinem eigenen WebDAV-Server ablegt, unterliegen ausschließlich der Verfügungsgewalt des Nutzers.

## 7. Rechte der Betroffenen

Da der Entwickler keine personenbezogenen Daten verarbeitet, sind Auskunfts-, Lösch- und Berichtigungsansprüche gegenüber dem Entwickler gegenstandslos. Für Daten auf dem eigenen WebDAV-Server ist der Nutzer selbst Verantwortlicher im Sinne der DSGVO.

## 8. Kontakt

Bei Fragen zur Datenschutzerklärung oder zur App selbst: andre.schmidt.be@icloud.com
