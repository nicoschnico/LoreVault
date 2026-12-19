---
id: economy.synergy.<slug>
schema: village-manager/economy-entry-v1
kind: synergy
name: "<Name>"
description: "<Beschreibung>"
version: 1
status: draft
currency: GM
participants:
  - ref_kind: industry
    ref_id: economy.industry.<slug>
    minimum_level: 1
  - ref_kind: building
    ref_id: economy.building.<slug>
    minimum_level: 1
requirements: []
calculation:
  type: open
  inputs: []
  value: null
  unit: null
  status: open
effects: []
extensions: {}
---

# <Name>

## Erläuterung

<Beschreibung der Wechselwirkung>

## Berechnungsregel

`type` legt die Art der Berechnung fest, zum Beispiel `add`, `multiply`, `percentage`, `per_unit`, `min`, `max` oder `open`. `inputs` nennt die Werte, aus denen der Effekt berechnet wird. Formeln gehören in strukturierte Felder und nicht ausschließlich in Fließtext.
