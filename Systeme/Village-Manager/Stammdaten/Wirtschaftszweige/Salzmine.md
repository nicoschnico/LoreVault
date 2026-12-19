---
id: economy.industry.salt-mine
schema: village-manager/economy-entry-v1
kind: industry
name: Salzmine
description: Abbau und wirtschaftliche Nutzung von Salzvorkommen.
version: 1
status: active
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
    name: Grundstufe
    description: Bestehender Salzabbau in kleinem Dorfmaßstab.
    development_duration:
      value: null
      unit: economic_period
      status: open
    development_costs: []
    gross_income:
      - category_ref: economy.flow.other-income
        value: 150
        status: confirmed
        currency: GM
        occurrence: periodic_income
        basis: month
        quantity: 1
    base_profit: []
    recurring_costs:
      - category_ref: economy.flow.operating
        value: 50
        status: confirmed
        currency: GM
        occurrence: recurring
        basis: month
        quantity: 1
    workforce:
      unskilled: null
      skilled: []
    production_capacity: []
    requirements: []
    improvement_refs: []
    synergy_refs: []
requirements: []
possible_improvements: []
synergies: []
vulnerabilities: []
extensions: {}
---

# Salzmine

```dataviewjs
const data = dv.current();
const level = data.levels.find(entry => entry.level === 1);
const income = level.gross_income[0];
const operatingCost = level.recurring_costs[0];

dv.table(
  ["Bruttoeinnahmen", "Betriebskosten", "Nettogewinn"],
  [[
    `${income.value} ${income.currency}/${income.basis}`,
    `${operatingCost.value} ${operatingCost.currency}/${operatingCost.basis}`,
    `${income.value - operatingCost.value} GM/month`
  ]]
);
```

Der Nettogewinn wird aus Bruttoeinnahmen minus Betriebskosten abgeleitet und nicht als unabhängiger Stammdatenwert gespeichert. Arbeitskräftebedarf, Fördermenge, Baukosten, Baudauer und weitere Entwicklungsstufen sind noch offen.

Der konkrete Standort der Salzmine in Spiglia ist unter [[Spiglische Salzgruben]] dokumentiert.
