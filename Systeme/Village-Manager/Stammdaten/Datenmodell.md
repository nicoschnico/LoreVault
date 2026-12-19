---
id: system.village-manager.data-model
schema: village-manager/document-v1
kind: system-documentation
name: Wirtschaftsdatenmodell
version: 1
status: active
---

# Wirtschaftsdatenmodell

## Formatentscheidung

Wirtschaftliche Einträge werden als Markdown-Dateien mit YAML-Frontmatter gespeichert.

Gründe:

- Markdown mit Frontmatter ist bereits die Konvention im Vault.
- Menschen können Beschreibungen und Kontext direkt in Obsidian lesen.
- Python kann den Frontmatter-Block mit einem YAML-Parser auswerten.
- Das JSON-Schema validiert den aus YAML erzeugten Objektbaum, ohne ein zweites, synchron zu pflegendes JSON-Datenmodell einzuführen.
- Jede Datei besitzt genau einen Stammdateneintrag; ergänzende Tabellen sind nur Darstellungs- und keine Primärdaten.

## Gemeinsamer Eintrag

Jeder wirtschaftliche Eintrag besitzt:

| Feld | Bedeutung |
| --- | --- |
| `id` | Global stabile ID, die nie aufgrund von Name, Pfad oder Text geändert wird |
| `schema` | Schema- und Versionskennzeichnung |
| `kind` | Wirtschaftszweig, Gebäude, Verbesserung, Ressource, Synergie, Zustand oder Protokoll |
| `name` | Lesbare Bezeichnung |
| `description` | Kurze Beschreibung |
| `version` | Versionsnummer des Eintrags |
| `status` | `active`, `draft`, `deprecated` oder `archived` |
| `currency` | Für wirtschaftliche Werte ausschließlich `GM` |
| `extensions` | Optionale, versionierte Zusatzdaten; Kernlogik bleibt davon unabhängig |

## ID-Konvention

IDs sind kleingeschrieben, ASCII-basiert und durch Punkte getrennt:

- `economy.industry.<slug>`
- `economy.building.<slug>`
- `economy.upgrade.<slug>`
- `economy.resource.<slug>`
- `economy.synergy.<slug>`
- `economy.flow.<slug>`
- `village.state.<slug>`
- `village.turn.<slug>`

IDs werden nicht lokalisiert. Anzeigenamen können sich ändern. Gelöschte oder ersetzte Einträge werden nicht wiederverwendet; `status` wird statt dessen auf `deprecated` oder `archived` gesetzt.

## Geldwerte und Einheiten

Jeder Geldwert verwendet das gemeinsame Objekt:

```yaml
- category_ref: economy.flow.construction
  value: null
  status: open
  currency: GM
  occurrence: one_time
  basis: project
  quantity: 1
```

`status: open` bedeutet nicht null festgelegt. `value: 0` ist nur für ausdrücklich kosten- oder ertragslose Optionen zulässig. Zulässige Kategorien und Bedeutungen stehen im [[Kosten-Einnahmen-Katalog]].

Bruttoeinnahmen werden in `gross_income`, laufende Kosten in `recurring_costs` und ein ausdrücklich festgelegter Grundgewinn in `base_profit` geführt. Ein Nettogewinn wird nicht zusätzlich als unabhängiger Geldwert gespeichert, sondern aus Einnahmen minus Kosten berechnet.

Für Geldwerte gilt:

| Feld | Zweck |
| --- | --- |
| `occurrence` | `one_time`, `recurring` oder `periodic_income` |
| `basis` | `day`, `economic_period`, `month`, `project` oder `unit` |
| `quantity` | Anzahl der betroffenen Einheiten; Standard ist `1` |
| `status` | `open`, `confirmed` oder `obsolete` |

## Voraussetzungen und Referenzen

Voraussetzungen werden nicht als Freitext ausgedrückt, sondern als Daten:

```yaml
- ref_kind: building
  ref_id: economy.building.example
  test: level_at_least
  value: 1
```

Unterstützte Beziehungen sind `ref_kind` und `ref_id` für vorhandene Stammdaten sowie generische `extensions` für später eingeführte Mechaniken. Die Berechnungslogik liest nur normalisierte Felder und darf Stammdaten nicht anhand von Namen nachschlagen.

## Arbeitskräfte und Kapazität

Arbeitskräftebedarfe werden je Entwicklungsstufe getrennt:

```yaml
workforce:
  unskilled: null
  skilled:
    - skill_ref: economy.skill.<slug>
      quantity: null
      status: open
```

Produktionskapazitäten nennen immer die Ressource, Menge, Mengeneinheit und den Bezugszeitraum:

```yaml
production_capacity:
  - resource_ref: economy.resource.<slug>
    value: null
    unit: "<Einheit>"
    basis: economic_period
    status: open
```

Damit kann dieselbe Berechnung Ressourcen mit unterschiedlichen Mengeneinheiten verarbeiten, ohne die Einheiten aus Freitext erraten zu müssen.

## Effekte

Mechanische Änderungen werden als atomare Effekte dargestellt:

```yaml
- target: capacity
  target_id: economy.resource.example
  operation: multiply
  value: null
  basis: economic_period
  status: open
```

Gültige Operationen sind `add`, `subtract`, `multiply`, `set`, `min`, `max`, `flag` und `open`. Alle Effekte besitzen einen `target`; Werte und Einheiten bleiben damit eindeutig.

## Erweiterbarkeit

Neue Typen oder spätere Sonderfelder werden zuerst in `extensions` abgelegt. Wird ein Feld für mehrere Einträge nötig, erhält es eine Version im gemeinsamen Schema. Bestehende IDs, Bedeutungen und Dorfzustandsreferenzen bleiben stabil.

Neue Wirtschaftszweige, Gebäude, Verbesserungen, Ressourcen und Synergien benötigen dadurch keine Änderung der Grundberechnung, solange sie die vorhandenen Strukturen für Voraussetzungen, Effekte und Geldwerte verwenden.

## Dorfzustand als Snapshot

Ein Dorfzustand enthält nur:

- Referenzen auf Stammdaten
- aktuelle Level und Mengen
- Arbeitskräftezuweisungen
- laufende Projekte
- Schäden und Effekte
- Lager und Kasse
- Status des aktuellen Turns

Ein erneutes Erfassen von Stammdatenpreisen, Dauern oder Ertragssätzen im Zustand ist unzulässig. Berechnungsstände, die aus Stammdaten abgeleitet wurden, sind Zwischenergebnisse und werden im Turnprotokoll dokumentiert.
