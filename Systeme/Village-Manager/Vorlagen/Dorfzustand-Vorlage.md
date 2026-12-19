---
id: village.state.<slug>
schema: village-manager/village-state-v1
kind: village_state
name: "<Dorfname> – Zustand"
description: "<Zustand eines konkreten Dorfes>"
version: 1
status: draft
currency: GM
economy_master_version: null
date:
  year: null
  month: null
  period: null
treasury:
  balance: null
  currency: GM
  status: open
workforce:
  unskilled_available: null
  skilled_available: []
  assignments: []
industries: []
buildings: []
upgrades: []
resources: []
active_projects: []
damage: []
temporary_effects: []
last_turn_ref: null
extensions: {}
---

# <Dorfname> – Zustand

Diese Datei ist eine Zustandsvorlage, keine konkrete Dorfdefinition. Für die tatsächliche Nutzung wird das Template kopiert und mit einer neuen, dauerhaften `id` versehen.

## Referenzregeln

Besitz wird als Verweis gespeichert:

```yaml
industries:
  - master_ref: economy.industry.<slug>
    level: 1
    workforce_assigned: []
    assigned_upgrade_refs: []
    condition: active
```

Gebäude, Verbesserungen und Ressourcen folgen demselben Prinzip. Preise, Dauern, Erträge und Kosten werden nicht aus den Stammdaten kopiert.

## Arbeitskräfte

Fachkräfte haben eine Spezialisierungs-ID, keine freie neue Berufsbezeichnung:

```yaml
skilled_available:
  - skill_id: economy.skill.<slug>
    total: null
    assigned: null
    status: open
```

## Veränderungen

Der Dorfzustand wird nur durch nachvollziehbare Turnschritte geändert. Jede Änderung erhält eine Quelle im aktuellen Turnprotokoll.
