# Freewood-CodexData – Änderungen und Details · Changelog and details

Die vollständige bisherige Beschreibung mit allen Versionseinträgen (vorher README.md). The complete previous description with all version entries (formerly README.md). Kurzfassung · Summary: [README.md](README.md).

**Deutsch & English · German & English.** Autor · Author: Lacustat. Version 0.1.1 · Interface 16001 (World of Warcraft: Forever).

## Inhalt · Contents
- [Deutsch](#deutsch)
- [English](#english)

## Deutsch

### Was ist das?
Startdaten für den Freewood-Codex: Questketten, Item-Drops, Händler, Rollen und Spawn-Punkte aus dem Vanilla-Spiel (aus pfQuest, MIT-Lizenz). Reine Daten, kein eigener Reiter.

### Funktionen
- Wird vom Codex automatisch geladen, wenn der Ordner vorhanden ist.
- Live-Daten und eigene Beobachtungen gehen immer vor; die Startdaten füllen nur Lücken.
- Enthält die Vorlage für Namen (Quests, Kreaturen, Objekte, Items).

### Abhängigkeiten
- Benötigt: –
- Optional: Freewood-Codex (lädt die Daten)

### Befehle
Keine eigenen Befehle.

### Installation
Den Ordner `Freewood-CodexData` nach `World of Warcraft\_forever_\Interface\AddOns\` kopieren. Neue Dateien lädt das Spiel erst nach einem kompletten Neustart; ein `/reload` genügt nur, wenn sich bestehende Dateien geändert haben. Fehler sichtbar machen: `/console scriptErrors 1`, danach `/reload`.

### Hinweise

- Die Daten stammen aus pfQuest (MIT-Lizenz), siehe `LICENSE-pfQuest.txt` und `NOTICE.txt`. Forever hat andere Items als Vanilla; die Daten dienen als Startpunkt und wachsen durch das Spielen.

### Lizenz
GPL-3.0, siehe `LICENSE`.

---

## English

### What is it?
Starter data for the Freewood Codex: quest chains, item drops, vendors, roles and spawn points from vanilla (from pfQuest, MIT license). Pure data, no tab of its own.

### Features
- Loaded by the Codex automatically when the folder is present.
- Live data and your own observations always win; the starter data only fills gaps.
- Contains the name template (quests, creatures, objects, items).

### Dependencies
- Required: –
- Optional: Freewood-Codex (lädt die Daten)

### Commands
No commands of its own.

### Installation
Copy the folder `Freewood-CodexData` to `World of Warcraft\_forever_\Interface\AddOns\`. New files only load after a full game restart; a `/reload` is enough only when existing files changed. To see errors: `/console scriptErrors 1`, then `/reload`.

### Notes

- The data comes from pfQuest (MIT license), see `LICENSE-pfQuest.txt` and `NOTICE.txt`. Forever has different items than vanilla; the data is a starting point and grows as you play.

### License
GPL-3.0, see `LICENSE`.
