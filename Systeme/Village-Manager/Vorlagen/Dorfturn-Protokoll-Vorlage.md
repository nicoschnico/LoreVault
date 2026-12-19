---
id: village.turn.<slug>
schema: village-manager/turn-report-v1
kind: village_turn
name: "<Dorfname> – Dorfturn <Periode>"
description: "<Ergebnisprotokoll des Dorfturns>"
version: 1
status: draft
village_state_ref: village.state.<slug>
period:
  year: null
  month: null
  economic_period: null
dice_mode:
  value: open
  selected_at: null
  player_selection: null
rolls: []
calculation_steps: []
state_changes: []
summary:
  opening_treasury: null
  costs: null
  income: null
  closing_treasury: null
  currency: GM
  status: open
incomplete_items: []
extensions: {}
---

# <Dorfname> – Dorfturn <Periode>

## Status

**Aktiver Würfelmodus:** `<automatic oder manual>`

Der Modus wird einmal zu Beginn gesetzt. Jeder Eintrag unter `rolls` übernimmt diesen Modus; ein Wechsel innerhalb desselben Turns ist nicht zulässig.

## Würfelprotokoll

```yaml
- id: roll.<laufende-nummer>
  period_or_phase: "<Monat oder Abschnitt>"
  purpose: "<Zweck>"
  die: d6
  result: null
  source: manual
  rolled_at: null
  consequence: "<abgeleitete Konsequenz>"
```

`result` dokumentiert ausschließlich das tatsächliche Würfelergebnis. `consequence` dokumentiert die daraus abgeleitete Entscheidung. Beide Felder werden nicht vermischt.

## Berechnungsschritte

Jeder Rechenschritt hält die verwendeten Stammdaten-IDs, Eingabewerte, Operation und das Ergebnis fest. Offene Werte oder fehlende Würfe markieren den Turn als unvollständig und werden nicht ersetzt.
