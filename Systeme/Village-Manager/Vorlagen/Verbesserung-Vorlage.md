---
id: economy.upgrade.<slug>
schema: village-manager/economy-entry-v1
kind: upgrade
name: "<Name>"
description: "<Beschreibung>"
version: 1
status: draft
currency: GM
targets:
  - ref_kind: industry
    ref_id: economy.industry.<slug>
investment_costs:
  - category_ref: economy.flow.investment
    value: null
    status: open
    currency: GM
    occurrence: one_time
    basis: project
    quantity: 1
implementation_duration:
  value: null
  unit: day
  status: open
requirements: []
effects:
  - target: capacity
    target_id: economy.resource.<slug>
    operation: open
    value: null
    basis: economic_period
    status: open
extensions: {}
---

# <Name>

## Erläuterung

<Ausführliche Beschreibung der Verbesserung>

## Ziel und Effekte

`targets` nennt alle zulässigen Stammdatenziele. Ein Ziel ohne passende Voraussetzung ist nicht automatisch verfügbar. Effekte dürfen Ertrag, Kosten, Stabilität und Kapazität verändern.
