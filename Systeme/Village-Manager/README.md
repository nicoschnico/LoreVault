---
id: system.village-manager
schema: village-manager/document-v1
kind: system-documentation
name: Village-Manager
version: 1
currency: GM
status: draft
---

# Village-Manager

Der Village-Manager trennt wirtschaftliche Stammdaten von veränderlichem Dorfzustand. Ein wirtschaftlicher Wert wird deshalb nur in der zuständigen Stammdatendatei gepflegt; Zustände verweisen ausschließlich über stabile IDs darauf.

## Ablage

- [[Datenmodell]]: IDs, Referenzen, gemeinsame Felder und Erweiterungsregeln
- [[Kosten-Einnahmen-Katalog]]: einheitliche Wert-, Kosten- und Einnahmekategorien
- [[Wirtschaftszweig-Vorlage]]: Vorlage für neue Wirtschaftszweige
- [[Gebäude-Vorlage]]: Vorlage für Gebäude und Infrastruktur
- [[Verbesserung-Vorlage]]: Vorlage für Verbesserungen
- [[Ressource-Vorlage]]: Vorlage für Ressourcen und Waren
- [[Synergie-Vorlage]]: Vorlage für wirtschaftliche Zusammenhänge
- [[Dorfzustand-Vorlage]]: Vorlage für den späteren Zustand eines Dorfes
- [[Dorfturn-Protokoll-Vorlage]]: Vorlage für Ergebnis- und Würfelprotokolle
- [[Würfelmodi]]: verbindliche Regeln für automatische und manuelle Würfe
- [Skill village-economy](../../.github/skills/village-economy/SKILL.md): vollständiger Ausführungsablauf für Agenten in beiden Modi

Das JSON-Schema befindet sich in `Systeme/Village-Manager/Schema/village-manager.schema.json`. Markdown bleibt das primäre Ablageformat: Das YAML-Frontmatter ist maschinenlesbar, während der Textkörper frei für erläuternde Obsidian-Dokumentation bleibt.

## Stammdaten und Zustand

Stammdaten beschreiben, was grundsätzlich existiert:

- Wirtschaftszweige
- Gebäude und Infrastruktur
- Verbesserungen
- Ressourcen und Waren
- Synergien
- Kosten- und Einnahmekategorien

Dorfzustände beschreiben, was ein konkretes Dorf besitzt oder erlebt:

- aktuelle Entwicklungsstufen
- verfügbare und eingesetzte Arbeitskräfte
- angefangene Investitionen
- Lagerbestände
- Schäden und Einschränkungen
- laufender Dorfturn und Würfelmodus

Stammdaten dürfen keine dorfbezogenen Besitz- oder Fortschrittswerte enthalten. Dorfzustände dürfen keine kopierten Preise, Erträge oder Regeln enthalten.

## Noch offene Werte

In den Vorlagen werden nicht festgelegte Preise, Erträge, Dauern und andere Werte weiterhin als `null` zusammen mit `status: open` geführt. Ein offener Wert darf nicht als `0` interpretiert werden und verhindert die wirtschaftliche Berechnung, bis er festgelegt wurde. Bestätigte Werte existieren nur dort, wo sie ausdrücklich erfasst wurden, beispielsweise im Wirtschaftszweig [[Salzmine]].

## Nächste Verwendung

1. Vorlagen kopieren und mit eindeutigen IDs füllen.
2. Den YAML-Block gegen das JSON-Schema prüfen.
3. Nicht festgelegte Werte offen lassen.
4. Für einen Dorfzustand nur nach `master_ref` auf Stammdaten verweisen.
5. Pro Dorfturn genau einen Würfelmodus wählen und unverändert beibehalten.

## Agenten-Skill

Für Dorfturns und wirtschaftliche Bearbeitung ist der repository-eigene Skill `village-economy` vorgesehen. Er wählt bzw. respektiert den Turnmodus, erzwingt kryptografische Würfe im automatischen Modus, fragt im manuellen Modus jeden fehlenden Wurf einzeln ab und protokolliert Ergebnis sowie Konsequenz getrennt.
