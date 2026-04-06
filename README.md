# Geschenke-Manager

Web-App zum Verwalten von Geschenken und Geschenkideen. Man kann Personen anlegen, Ideen sammeln und dann bei Bedarf zu einem richtigen Geschenk umwandeln. Das Ganze läuft mit Next.js 14, SQLite und Tailwind.

## Features

- Personen mit Geburtstag und Notizen anlegen
- Geschenkideen sammeln (mit Links, Bildern, Beschreibung)
- Ideen per Klick in geplante Geschenke umwandeln (mit Anlass + Datum)
- To-dos zu Geschenken hinzufügen (z.B. "Geschenkpapier kaufen")
- Eigene Anlässe neben Geburtstag und Weihnachten erstellen
- Dashboard mit anstehenden Geburtstagen und Weihnachtsstatus
- Teilbare Links für Geschenklisten (read-only, ohne Login)
- HTML-Export der gesamten Geschenkliste
- E-Mail-Erinnerungen für Geburtstage (monatlich) und Weihnachten (wöchentlich im Dezember)
- KI-Geschenkvorschläge über Groq (llama-3.3-70b-versatile)

## Tech Stack

Next.js 14 (App Router), TypeScript, SQLite (better-sqlite3), Drizzle ORM, Tailwind + shadcn/ui, Lucide Icons, node-cron + nodemailer für E-Mails, Groq API für KI-Vorschläge.

## Setup

Voraussetzungen: Node.js 20+ und npm.

```bash
npm install
npm run db:migrate    # erstellt die DB unter data/geschenke.db
```

Anschließend `.env.example` nach `.env.local` kopieren und die Werte eintragen:

```env
GROQ_API_KEY=          # für KI-Vorschläge

# E-Mail (optional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=

NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Die Migration legt automatisch einen Admin-Account an (`admin@example.com` / `admin123`). Das Passwort sollte nach dem ersten Login geändert werden.

Entwicklungsserver starten:

```bash
npm run dev
```

Die App ist dann unter [http://localhost:3000](http://localhost:3000) erreichbar.

Für Produktion:

```bash
npm run build && npm start
```

## Projektstruktur

```
src/
  app/              Seiten und API-Routen (Next.js App Router)
    page.tsx        Dashboard
    persons/        Personenliste, Detail, Erstellen
    gifts/[id]/     Geschenk bearbeiten
    occasions/      Anlässe verwalten
    share/[token]/  Öffentliche Teilen-Seite
    api/            REST-Endpunkte
  components/       React-Komponenten
  lib/
    db/             Schema, DB-Verbindung, Migration
    actions/        Server Actions (persons, gifts, occasions, tasks, share)
    ai.ts           Groq-Integration
    notifications.ts  E-Mail-Versand
    cron.ts         Cronjobs
data/               SQLite-Datenbank (wird automatisch erstellt)
public/uploads/     Hochgeladene Bilder
```

## API-Routen

- `GET /api/export` -- Geschenkliste als HTML-Datei herunterladen
- `POST /api/suggest` -- KI-Geschenkvorschläge generieren (Body: `{ personId }`)
- `GET /api/notifications?key=...&type=birthday` -- Geburtstagserinnerungen verschicken
- `GET /api/notifications?key=...&type=christmas` -- Weihnachtsstatus verschicken
- `GET /api/notifications?key=...&type=occasions` -- Erinnerungen für eigene Anlässe
- `POST /api/upload` -- Bild hochladen

Die Notifications-Route ist mit einem API-Key abgesichert (siehe `route.ts`).

## E-Mail-Benachrichtigungen

Gesteuert über node-cron:
- **Geburtstage:** am 1. jedes Monats, 9:00 Uhr
- **Weihnachten:** jeden Montag im Dezember, 9:00 Uhr

Setzt eine gültige SMTP-Konfiguration in `.env.local` voraus.