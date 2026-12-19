---
id: economy.resource.<slug>
schema: village-manager/economy-entry-v1
kind: resource
name: "<Name>"
description: "<Beschreibung>"
version: 1
status: draft
currency: GM
unit: "<Einheit>"
production_or_procurement_costs:
  - category_ref: economy.flow.procurement
    value: null
    status: open
    currency: GM
    occurrence: one_time
    basis: unit
    quantity: 1
sale_prices:
  - category_ref: economy.flow.sale
    value: null
    status: open
    currency: GM
    occurrence: periodic_income
    basis: unit
    quantity: 1
uses: []
industry_dependencies: []
resource_dependencies: []
extensions: {}
---

# <Name>

## Erläuterung

<Beschreibung, Verwendungszwecke und wirtschaftlicher Kontext>

## Abhängigkeiten

`industry_dependencies` enthält Wirtschaftszweig-IDs, die die Ressource produzieren, beschaffen oder verarbeiten. `resource_dependencies` enthält für Produktion oder Verwendung benötigte Ressourcen.
