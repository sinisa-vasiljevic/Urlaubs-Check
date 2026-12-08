# Urlaubs-Check v1.0.0 – lokaler Teststand für GitHub Pages

## GitHub Pages
1. Neues GitHub-Repository erstellen, z. B. `urlaubs-check`.
2. Alle Dateien aus diesem Ordner direkt ins Stammverzeichnis des Repositories hochladen.
3. Unter **Settings → Pages** die Veröffentlichung aus `main` und `/ (root)` aktivieren.
4. Nach dem Veröffentlichen die GitHub-Pages-Adresse im Browser öffnen. Auf dem iPhone über Safari → Teilen → Zum Home-Bildschirm hinzufügen.

## Bereits nutzbar
- Dunkles, responsives PWA-Design und großes App-Icon
- Familienübersicht: Gemeinsam, Sinisa, Mama, drei Kinder
- Kategorien/Aufgaben, rot/grün, Filter „Nur offene“, Fortschritt
- Sicherheitsabfrage für jeden Haken und Löschvorgänge
- Aufgabenhistorie und allgemeines Änderungsprotokoll
- Kategorien und Aufgaben bearbeiten, Listen an mehrere Personen kopieren
- Vorlagen, neue Urlaubs-Checks, Archivmarkierung, Zurücksetzen
- Papierkorb und Wiederherstellung von Aufgaben, Kategorien und ersetzten Listen
- Lokale Speicherung, Offline-Aufruf nach erstem erfolgreichen Laden, JSON-Export/-Import
- Rollen-Vorschau im selben Browser

## WICHTIG: Noch kein produktiver Familienbetrieb
Dieser Stand ist ein **lokal funktionsfähiger Teststand**, keine sichere Multiuser-Freigabe.
- Es gibt noch **keine echte Anmeldung**, Firebase Authentication, Firestore oder Geräte-Synchronisierung. Die Rollen-Vorschau ist keine Sicherheitsgrenze.
- Daten werden ausschließlich in `localStorage` dieses Browsers gespeichert. Browserdaten löschen kann Daten vernichten. Bitte regelmäßig JSON-Export verwenden.
- Offline-Nutzung ist nur für bereits gecachte App und lokale Daten möglich. Es gibt **keine** geräteübergreifende Offline-Konfliktauflösung Master > Admin > User.
- Benutzer-/Rollenverwaltung ist derzeit nur eine Vorschau und nicht serverseitig geschützt.
- Archivierte Urlaube können derzeit weiter geöffnet/bearbeitet werden.
- Kein echter E2E-Test auf iPhone/Android oder GitHub Pages wurde ausgeführt.

**Vor produktivem Einsatz fehlen:** Firebase-Projektkonfiguration, Authentifizierung mit Einladungen, Firestore-Sicherheitsregeln, sichere Transaktionen und Konfliktauflösung, Echtzeit-Listener, Offline-Synchronisierung sowie Geräte-End-to-End-Tests. Keine geheimen Firebase-Service-Account-Schlüssel in GitHub hochladen.
