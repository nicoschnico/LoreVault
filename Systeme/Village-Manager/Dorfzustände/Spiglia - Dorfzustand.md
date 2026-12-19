---
id: village.state.spiglia
schema: village-manager/village-state-v1
kind: village_state
name: Spiglia – Dorfzustand
description: Wirtschaftlicher Zustand des Dorfes Spiglia.
version: 1
status: active
currency: GM
economy_master_version: 1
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
industries:
  - master_ref: economy.industry.salt-mine
    level: 1
    workforce_assigned: []
    assigned_upgrade_refs: []
    condition: active
buildings: []
upgrades: []
resources: []
active_projects: []
damage: []
temporary_effects: []
last_turn_ref: null
extensions: {}
---

# Spiglia – Dorfzustand

Das Dorf [[Spiglia]] besitzt eine aktive Salzmine auf Entwicklungsstufe 1. Sämtliche Kosten- und Einnahmewerte werden über `master_ref: economy.industry.salt-mine` aus den Stammdaten [[Salzmine]] ermittelt.

Die monatlichen Bruttoeinnahmen, Betriebskosten und der abgeleitete Nettogewinn werden aus der referenzierten Stammdatendatei gelesen und hier nicht kopiert. Kasse, Datum, Arbeitskräfte und weitere wirtschaftliche Inhalte sind noch offen.
