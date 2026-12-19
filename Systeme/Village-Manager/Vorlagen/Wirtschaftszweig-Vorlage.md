---
id: economy.industry.<slug>
schema: village-manager/economy-entry-v1
kind: industry
name: "<Name>"
description: "<Beschreibung>"
version: 1
status: draft
currency: GM
investment_costs:
  - category_ref: economy.flow.investment
    value: null
    status: open
    currency: GM
    occurrence: one_time
    basis: project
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
levels:
  - level: 1
    name: "Grundstufe"
    description: "<Beschreibung>"
    development_duration:
      value: null
      unit: economic_period
      status: open
    development_costs: []
    gross_income: []
    base_profit: []
    recurring_costs: []
    workforce:
      unskilled: null
      skilled: []
    production_capacity:
      - resource_ref: economy.resource.<slug>
        value: null
        unit: "<Einheit>"
        basis: economic_period
        status: open
    requirements: []
    improvement_refs: []
    synergy_refs: []
requirements: []
possible_improvements: []
synergies: []
vulnerabilities: []
extensions: {}
---

# <Name>

## Erläuterung

<Ausführliche Beschreibung des Wirtschaftszweigs>

## Hinweise zur Pflege

- Für jede Entwicklungsstufe werden Ertrag, Kosten, Arbeitskräfte, Kapazität und Dauer innerhalb der Stufe definiert.
- `possible_improvements` enthält IDs aus Verbesserungseinträgen; Kopien der Verbesserungseffekte gehören nicht hierher.
- `vulnerabilities` verweist auf Ereigniskategorien oder später definierte Ereignis-IDs.
- Nicht festgelegte Werte bleiben `null` mit `status: open`.
