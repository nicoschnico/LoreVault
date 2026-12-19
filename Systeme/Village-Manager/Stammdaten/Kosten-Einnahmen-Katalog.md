---
id: economy.flow.catalog
schema: village-manager/flow-catalog-v1
kind: flow_catalog
name: Kosten- und Einnahmenkatalog
version: 1
currency: GM
status: active
flows:
  - id: economy.flow.purchase
    name: Anschaffung
    flow_type: cost
    default_occurrence: one_time
    default_basis: unit
  - id: economy.flow.construction
    name: Bau
    flow_type: cost
    default_occurrence: one_time
    default_basis: project
  - id: economy.flow.investment
    name: Investition
    flow_type: cost
    default_occurrence: one_time
    default_basis: project
  - id: economy.flow.upgrade
    name: Entwicklung oder Ausbau
    flow_type: cost
    default_occurrence: one_time
    default_basis: project
  - id: economy.flow.operating
    name: Laufende Betriebskosten
    flow_type: cost
    default_occurrence: recurring
    default_basis: economic_period
  - id: economy.flow.maintenance
    name: Unterhalt
    flow_type: cost
    default_occurrence: recurring
    default_basis: economic_period
  - id: economy.flow.procurement
    name: Beschaffung oder Produktion
    flow_type: cost
    default_occurrence: one_time
    default_basis: unit
  - id: economy.flow.repair
    name: Reparatur
    flow_type: cost
    default_occurrence: one_time
    default_basis: project
  - id: economy.flow.base-profit
    name: Grundgewinn
    flow_type: income
    default_occurrence: periodic_income
    default_basis: economic_period
  - id: economy.flow.sale
    name: Verkauf
    flow_type: income
    default_occurrence: periodic_income
    default_basis: unit
  - id: economy.flow.other-income
    name: Sonstige periodische Einnahme
    flow_type: income
    default_occurrence: periodic_income
    default_basis: economic_period
bases:
  - id: day
    name: pro Tag
  - id: economic_period
    name: pro Wirtschaftsperiode
  - id: month
    name: pro Monat
  - id: project
    name: pro Bau- oder Entwicklungsprojekt
  - id: unit
    name: pro Einheit
occurrences:
  - id: one_time
    name: einmalig
  - id: recurring
    name: laufend
  - id: periodic_income
    name: periodische Einnahme
---

# Kosten- und Einnahmenkatalog

Alle Geldbeträge verwenden die Währung **GM**. `basis` beschreibt, worauf sich ein Betrag bezieht; `occurrence` beschreibt seine Fälligkeit. Beides muss angegeben werden, auch wenn der Katalog eine typische Kombination definiert.

Ein Eintrag referenziert eine Katalogart über `category_ref`. Neue Finanztypen werden nur hier ergänzt und erhalten eine neue ID. Bestehende Beträge müssen nicht kopiert werden.

Der Katalog enthält bewusst keine Preis- oder Kostenwerte.
