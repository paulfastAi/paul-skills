---
name: project-setup
description: >
  Initialisiere ein neues Freelance-Webprojekt mit Paul's Standard-Stack: Next.js, Tailwind,
  Supabase, Vercel/Netlify Deployment. Erstellt Projektstruktur, ARCHITECTURE.md, CLAUDE.md,
  und grundlegende Konfiguration. Nutze diesen Skill wenn der User ein neues Projekt starten
  will, "neues Projekt", "projekt aufsetzen", "website projekt", "kunde website" sagt.
---

# Projekt-Setup Skill

Dieses Skill initialisiert neue Web-Projekte für lokale SME-Kunden mit einer
standardisierten Struktur.

## Standard-Stack

- **Frontend**: Next.js + Tailwind CSS
- **Backend/DB**: Supabase
- **Hosting**: Vercel oder Netlify ($2-5/Monat pro Site)
- **Dev-Tool**: Claude Code

## Projekt-Initialisierung

Wenn ein neues Projekt gestartet wird:

1. **Erstelle die Grundstruktur:**
   ```
   projekt-name/
   ├── CLAUDE.md              # Regeln für Claude Code
   ├── ARCHITECTURE.md        # System-Architektur
   ├── src/
   │   ├── app/               # Next.js App Router
   │   ├── components/        # React Komponenten
   │   └── lib/               # Utilities, Supabase Client
   ├── public/                # Statische Assets
   ├── .env.local.example     # Umgebungsvariablen Template
   └── package.json
   ```

2. **CLAUDE.md muss enthalten:**
   - Stop-Test-Verify Zyklen bei jeder Änderung
   - ARCHITECTURE.md bei strukturellen Änderungen updaten
   - Keine Dateien löschen ohne explizite Bestätigung
   - Deutsche Kommentare im Code sind OK
   - Commit Messages auf Englisch

3. **ARCHITECTURE.md muss enthalten:**
   - Projektname und Kundenbeschreibung
   - Tech-Stack Übersicht
   - Datenmodell (Supabase Tabellen)
   - Seitenstruktur
   - Deployment-Konfiguration

## SEO Grundkonfiguration

Jede Seite braucht von Anfang an:
- Korrekte Meta-Tags (title, description)
- Open Graph Tags
- Strukturierte Daten (LocalBusiness Schema für lokale SMEs)
- Responsive Design (Mobile First)
- Deutsche Spracheinstellung (lang="de")

## Qualitäts-Checks

Vor dem Deployment immer prüfen:
- Lighthouse Score > 90 in allen Kategorien
- Alle Bilder optimiert (WebP, lazy loading)
- Kontaktformular funktioniert
- Impressum und Datenschutzerklärung vorhanden (DSGVO)
- Cookie-Banner falls nötig
