---
id: economy.building.<slug>
schema: village-manager/economy-entry-v1
kind: building
name: "<Name>"
description: "<Beschreibung>"
version: 1
status: draft
currency: GM
purchase_costs:
  - category_ref: economy.flow.purchase
    value: null
    status: open
    currency: GM
    occurrence: one_time
    basis: unit
    quantity: 1
construction_costs:
  - category_ref: economy.flow.construction
    value: null
    status: open
    currency: GM
    occurrence: one_time
    basis: project
    quantity: 1
construction_duration:
  value: null
  unit: day
  status: open
maintenance_costs:
  - category_ref: economy.flow.maintenance
    value: null
    status: open
    currency: GM
    occurrence: recurring
    basis: economic_period
    quantity: 1
requirements: []
mechanical_benefits: []
industry_effects: []
levels:
  - level: 1
    name: "Grundstufe"
    description: "<Beschreibung>"
    development_duration:
      value: null
      unit: day
      status: open
    development_costs: []
    mechanical_benefits: []
    industry_effects: []
    requirements: []
extensions: {}
---

# <Name>

## Erläuterung

<Ausführliche Beschreibung von Gebäude oder Infrastruktur>

## Wirkung

Mechanische Vorteile und Auswirkungen auf Wirtschaftszweige werden als Effekte mit `target`, `target_id`, `operation`, `value` und `basis` definiert. Freitext erklärt lediglich den Effekt; er ersetzt nicht die strukturierte Angabe.
