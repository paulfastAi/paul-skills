# Paul's Skills Marketplace

Persönliche Sammlung von Claude Code Skills für Web-Entwicklung, AI Automation und Freelance-Projekte.

## Installation

```bash
# 1. Marketplace in Claude Code registrieren (einmalig)
/plugin marketplace add paulfastAi/paul-skills

# 2. Plugins installieren
/plugin install website-tools@paul-skills
/plugin install dev-workflow@paul-skills
```

## Plugins

### `website-tools`
Skills für Website-Entwicklung und -Optimierung:
- **ui-ux-audit** — UI/UX Audit nach WCAG, Design-Konsistenz, Accessibility
- **seo-audit** — SEO Analyse mit 250+ Regeln, Core Web Vitals, Structured Data

### `dev-workflow`
Skills für konsistente Entwicklungspraktiken:
- **project-setup** — Neues Projekt mit Standard-Stack initialisieren (Next.js, Supabase, Vercel)

## Neuen Skill hinzufügen

### 1. Skill-Ordner erstellen

```bash
# Entscheide welchem Plugin der Skill gehört, oder erstelle ein neues
mkdir -p plugins/PLUGIN-NAME/skills/NEUER-SKILL

# Erstelle die SKILL.md
cat > plugins/PLUGIN-NAME/skills/NEUER-SKILL/SKILL.md << 'EOF'
---
name: neuer-skill
description: >
  Beschreibung was der Skill tut und wann er triggern soll.
  Sei "pushy" — lieber zu viele Trigger-Phrasen als zu wenige.
---

# Neuer Skill

Deine Instruktionen hier...
EOF
```

### 2. Plugin in marketplace.json registrieren (nur bei neuem Plugin)

Falls du ein komplett neues Plugin erstellst, füge es in
`.claude-plugin/marketplace.json` unter `plugins` hinzu:

```json
{
  "name": "mein-neues-plugin",
  "description": "Was es tut...",
  "source": "./plugins/mein-neues-plugin",
  "category": "development",
  "version": "1.0.0"
}
```

Und erstelle die Plugin-Manifest-Datei:

```bash
mkdir -p plugins/mein-neues-plugin/.claude-plugin
echo '{
  "name": "mein-neues-plugin",
  "version": "1.0.0",
  "description": "Was es tut...",
  "author": { "name": "Paul Fast" }
}' > plugins/mein-neues-plugin/.claude-plugin/plugin.json
```

### 3. Pushen und updaten

```bash
git add . && git commit -m "feat: add neuer-skill" && git push

# In Claude Code: Marketplace aktualisieren
/plugin marketplace update
```

## Skills von anderen Repos einbinden

```bash
# Beispiel: UI/UX Pro Max Skill von nextlevelbuilder
git clone https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git /tmp/uiux
cp /tmp/uiux/.claude/skills/ui-ux-pro-max/SKILL.md plugins/website-tools/skills/ui-ux-audit/SKILL.md
cp -r /tmp/uiux/.claude/skills/ui-ux-pro-max/references plugins/website-tools/skills/ui-ux-audit/ 2>/dev/null
cp -r /tmp/uiux/.claude/skills/ui-ux-pro-max/scripts plugins/website-tools/skills/ui-ux-audit/ 2>/dev/null
rm -rf /tmp/uiux
git add . && git commit -m "feat: add ui-ux-pro-max skill content" && git push
```

## Skill-Struktur (Referenz)

```
skill-name/
├── SKILL.md           # (Pflicht) YAML Frontmatter + Markdown Instruktionen
├── references/        # (Optional) Zusätzliche Docs, nur geladen wenn nötig
├── scripts/           # (Optional) Ausführbarer Code für deterministische Tasks
└── assets/            # (Optional) Templates, Icons, Fonts
```

**Progressive Disclosure:** Claude lädt nur was es braucht:
1. Name + Description → immer im Kontext (~100 Wörter)
2. SKILL.md Body → wenn der Skill triggert (<500 Zeilen ideal)
3. Referenz-Dateien → on demand (unbegrenzt)
