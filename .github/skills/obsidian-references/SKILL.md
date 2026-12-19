---
name: obsidian-references
description: Erstellt und korrigiert Obsidian-Wikilinks im LoreVault. Verwenden, wenn Markdown-Dateien miteinander verlinkt, bestehende interne Links geprüft oder Links beim Verschieben von Dateien angepasst werden.
---

# Obsidian-Dateien referenzieren

## Regeln

1. Referenziere Obsidian-Dateien mit Wikilinks und ohne `.md`-Endung.
2. Verwende bei einem im Vault eindeutigen Dateinamen nur den Dateinamen:

   `[[Glimmer Sonnenstrahl]]`

3. Wenn derselbe Dateiname mehrfach im Vault vorkommt, stelle den direkt übergeordneten Ordner voran:

   `[[NPCs/Glimmer Sonnenstrahl]]`

   Reicht der Parentordner allein nicht zur eindeutigen Auflösung, verwende den kürzesten nötigen Ordnerpfad:

   `[[Lore/Charaktere/Glimmer Sonnenstrahl]]`

4. Verwende keine Alias-Syntax mit `|`, wenn der Linktext dem Dateinamen entspricht:

   - Falsch: `[[NPCs/Glimmer Sonnenstrahl|Glimmer Sonnenstrahl]]`
   - Richtig bei eindeutigem Dateinamen: `[[Glimmer Sonnenstrahl]]`
   - Richtig bei mehrdeutigem Dateinamen: `[[NPCs/Glimmer Sonnenstrahl]]`

5. Prüfe vor dem Schreiben oder Korrigieren eines Links, ob der Dateiname im Vault mehrfach vorkommt. Verwende Ordnerpfade nicht ohne Not.

6. Behalte einen Alias nur bei, wenn ein ausdrücklich abweichender sichtbarer Text erforderlich ist, zum Beispiel:

   `[[Glimmer Sonnenstrahl|Glimmer]]`

   Solche Aliase dürfen nicht als redundanter Ersatz für einen vollständigen Dateinamen verwendet werden.

## Ablage und Anpassung

- Beim Erstellen neuer Referenzen gilt stets das kürzeste eindeutige Ziel.
- Beim Verschieben oder Umbenennen einer Datei müssen betroffene interne Links weiterhin eindeutig auflösen. Passe nur den Zielteil des Links an und behalte abweichende Alias- oder Abschnittssyntax bei.
- Anker und Blockreferenzen bleiben nach dem Dateiziel erhalten, zum Beispiel `[[Glimmer Sonnenstrahl#Persönlichkeit]]`.
- Wende diese Regeln nur auf Obsidian-Wikilinks an, nicht auf normale Markdown-Links oder externe URLs.
