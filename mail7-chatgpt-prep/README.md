# Inboxly — Mail7 TempMail Dashboard

Eine lokal ausführbare Website für temporäre E-Mail-Adressen mit Mail7. Nutzer erstellen eine Inbox, kopieren die Adresse, öffnen die offizielle ChatGPT-Registrierung und sehen eingehende E-Mails samt automatisch erkannten OTP-Codes und Bestätigungslinks.

Die Registrierung bei ChatGPT erfolgt manuell auf der offiziellen OpenAI-Seite. Diese App erstellt keine ChatGPT-Konten und umgeht keine Registrierungs- oder Sicherheitsprüfungen.

## Voraussetzungen

- Node.js 18 oder neuer
- Ein Mail7-Konto und ein API-Key: https://api.mail7.app

## Start unter Windows, macOS oder Linux

1. ZIP entpacken und den Projektordner öffnen.
2. `.env.example` in `.env` umbenennen bzw. kopieren.
3. In `.env` den eigenen API-Key eintragen:

   ```env
   MAIL7_API_KEY=m7_DEIN_API_KEY_HIER
   PORT=3000
   HOST=127.0.0.1
   ```

4. Im Projektordner ein Terminal öffnen und starten:

   ```bash
   npm start
   ```

5. Im Browser öffnen: http://localhost:3000

Es werden keine npm-Pakete benötigt. Node.js stellt den HTTP-Server und `fetch` bereits bereit.

## Funktionen

- Mail7-Inbox mit einem Klick erstellen
- Adresse kopieren
- Offizielle ChatGPT-Anmeldeseite öffnen: https://chatgpt.com/auth/login
- Neue E-Mails automatisch alle 8 Sekunden abrufen
- OTP-Code und Bestätigungslink anzeigen, sofern Mail7 sie erkennt
- Nachrichtentext lesen
- Inbox samt E-Mails löschen
- Lokale Zuordnung der Inboxen in `data.json` speichern

## Sicherheit & Hinweise

- Der Mail7-API-Key bleibt serverseitig in `.env` und wird nicht an den Browser ausgeliefert.
- Der Server bindet standardmäßig nur an `127.0.0.1` und ist damit nur lokal erreichbar.
- `.env` und `data.json` enthalten vertrauliche Informationen und gehören nicht in öffentliche Repositories.
- Mail7-Inboxen, die mit API-Key erstellt werden, gehören zum Mail7-Konto und laufen laut Mail7-Dokumentation nicht automatisch ab. Mail7 nennt im Free-Tarif u. a. ein Limit von fünf Inboxen pro Account und 100 empfangene Nachrichten pro Tag. Gelöschte Adressen können 90 Tage lang nicht erneut registriert werden.
- Die Website speichert keine ChatGPT-Passwörter und fragt diese auch nicht ab.
- Nutze temporäre E-Mail-Adressen nur, wenn der jeweilige Dienst sie zulässt. OpenAI kann bestimmte E-Mail-Domains ablehnen oder zusätzliche Prüfungen verlangen.

## API-Überblick

Der lokale Node-Server stellt `/api/health`, `/api/inboxes`, `/api/inboxes/:id/messages` und `/api/inboxes/:id/messages/:messageId` bereit. Er übersetzt die Aufrufe in Mail7-API-Anfragen und gibt nur die für das Frontend erforderlichen Daten zurück.
