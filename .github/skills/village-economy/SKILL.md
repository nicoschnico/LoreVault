---
name: village-economy
description: Führt das Wirtschaftssystem des LoreVault im manuellen oder automatischen Würfelmodus aus. Verwenden bei Dorfturns, Wirtschaftswürfen, Kosten-/Einnahmenberechnungen, Dorfzuständen sowie neuen Wirtschaftsstammdaten.
---

# Village-Economy

Verwende diesen Skill, wenn ein Dorfturn, eine wirtschaftliche Berechnung, ein Wirtschaftswert oder ein Dorfzustand im LoreVault bearbeitet wird.

## Systemgrundlage

Lies vor einer Verarbeitung mindestens:

- [[README]]
- [[Datenmodell]]
- [[Würfelmodi]]
- den konkreten Dorfzustand unter `Systeme/Village-Manager/Dorfzustände/`
- alle über `master_ref` referenzierten Wirtschaftsstammdaten
- [[Dorfturn-Protokoll-Vorlage]]

Wenn Links erstellt oder geändert werden, wende zusätzlich den Skill `obsidian-references` an.

## Unveränderliche Regeln

1. Stammdaten und Dorfzustand bleiben strikt getrennt.
2. Preise, Kosten, Dauern und Erträge stehen nur in Stammdaten.
3. Dorfzustände referenzieren Stammdaten über stabile `master_ref`-IDs.
4. Ein offener Wert (`value: null`, `status: open`) ist kein Nullwert und wird nicht durch eine Annahme ersetzt.
5. Nettogewinn wird aus Bruttoeinnahmen minus Kosten berechnet und nicht als redundanter Stammdatenwert gespeichert.
6. Der Würfelmodus wird einmal pro Dorfturn gewählt und nicht gewechselt.
7. Zufallsergebnis und abgeleitete Konsequenz bleiben getrennte Felder.
8. Ein Turn ist erst vollständig, wenn alle erforderlichen Würfe, Rechenwege, Zustandsänderungen und offenen Punkte protokolliert sind.

## Ablauf eines Dorfturns

### 1. Turn und Zustand ermitteln

1. Ermittele das Dorf anhand des [[Dorfzustand-Vorlage|Dorfzustands]] oder der vom Benutzer genannten Datei.
2. Prüfe `id`, `schema`, `kind`, `currency` und alle `master_ref`-Verweise.
3. Prüfe, ob bereits ein aktives Turnprotokoll für denselben Dorfzustand und Zeitraum existiert.
4. Ist noch kein Turnprotokoll vorhanden, kopiere [[Dorfturn-Protokoll-Vorlage]] und vergebe:
   - `id: village.turn.<dorf>-<zeitraum>`
   - `village_state_ref`
   - Jahr, Monat und Wirtschaftsperiode
5. Setze `status: draft`, solange der Turn nicht vollständig abgeschlossen ist.

### 2. Modus prüfen

Lies `dice_mode.value` aus dem Turnprotokoll.

- `automatic`: Gib den aktiven Modus sichtbar aus und fahre ohne Zwischenfrage mit allen fälligen Würfen fort.
- `manual`: Gib den aktiven Modus sichtbar aus und würfle niemals selbst.
- `open`: Frage den Benutzer gezielt nach dem gewünschten Modus. Verwende dafür nach Möglichkeit eine strukturierte Auswahl. Akzeptiere nur `automatic` oder `manual`. Speichere danach `value`, `selected_at` und die Auswahl des Spielers.

Frage niemals erneut nach dem Modus, wenn er bereits festgelegt ist. Wechsle ihn während eines laufenden Turns auch auf Wunsch nicht stillschweigend; ein neuer Modus erfordert einen neuen Dorfturn.

### 3. Erforderliche Würfe bestimmen

Sammle alle noch fehlenden zufallsbasierten Anforderungen als strukturierte Objekte:

```yaml
id: roll.<laufende-nummer>
period_or_phase: "<Monat oder Abschnitt>"
purpose: "<Zweck>"
die: d6
minimum: 1
maximum: 6
```

Führe keine Auswertung für eine Anforderung aus, solange ihr Ergebnis fehlt. Ordne jeden Wurf eindeutig dem Monat oder Spielabschnitt zu.

### 4A. Automatischer Modus

Führe jeden fälligen Wurf mit einer kryptografischen Zufallsquelle selbst aus:

- Node.js: `crypto.randomInt(1, seiten + 1)`
- Python, falls verfügbar: `secrets.randbelow(seiten) + 1`

Verwende keine Simulation, kein manuell gewähltes Ergebnis, keine vorherigen Ergebnisse und keine ergebnisorientierte Auswahl.

Protokolliere unmittelbar:

```yaml
- id: roll.1
  period_or_phase: "<Monat oder Abschnitt>"
  purpose: "<Zweck>"
  die: d6
  result: 4
  source: automatic
  rolled_at: "<ISO-8601-Zeitstempel>"
  consequence: "<abgeleitete Folge>"
```

Das Beispiel für `result` ist nur eine Form und kein vorgegebenes Ergebnis. Der tatsächlich erzeugte Wert ist zu speichern.

### 4B. Manueller Modus

1. Nenne Würfeltyp, Zweck und zulässigen Bereich.
2. Frage genau einen noch fehlenden Wurf beim Benutzer an; fordere mehrere Ergebnisse niemals in einer gemeinsamen Annahme oder Berechnung an.
3. Warte auf die Eingabe.
4. Prüfe, ob der Wert ganzzahlig und innerhalb von `minimum` bis `maximum` liegt.
5. Übernehme den Rohwert unverändert und protokolliere ihn mit `source: manual`.
6. Frage erst danach den nächsten Würfel an.

Erzeuge im manuellen Modus niemals selbst ein Ergebnis. Erfinde, ergänze oder ersetze auch fehlende Antworten nicht. Bei einem ungültigen Ergebnis fordere nur diesen Wurf erneut an.

### 5. Wirtschaft berechnen

Berechne je Entwicklungsstufe und Referenz:

1. Bruttoeinnahmen aus `gross_income` und bestätigten sonstigen Einnahmen
2. Laufende Kosten aus `recurring_costs`, Unterhalt und temporären Effekten
3. Einmalige Kosten nur für tatsächlich angefangene oder abgeschlossene Projekte
4. Synergie-, Gebäude- und Verbesserungseffekte auf die normierten Ziele
5. Nettogewinn als Einnahmen minus Kosten
6. Neue Kasse nur bei bekanntem `opening_treasury`

Vergleiche dieselben Einheiten und Zeiträume. Rechne Werte nicht über `day`, `month`, `economic_period`, `project` oder `unit` hinweg, ohne eine definierte Konversionsregel.

Dokumentiere jeden Schritt unter `calculation_steps` mit:

```yaml
- id: calculation.<laufende-nummer>
  purpose: "<Zweck>"
  master_refs:
    - "<Stammdaten-ID>"
  inputs: {}
  operation: "<Berechnung>"
  result: null
  status: open
```

Wenn eine notwendige Eingabe offen ist, setze den Schritt auf `status: open`, ergänze `incomplete_items` und behandle den Turn nicht als abgeschlossen.

### 6. Konsequenzen anwenden

Wende Würfelergebnisse erst nach dem protokollierten Rohwert an. Trage Veränderungen unter `state_changes` mit Quelle, vorherigem Wert, neuem Wert und Begründung ein.

Kopiere niemals Stammdatenpreise in den Zustand. Aktualisiere nur Level, Mengen, Besitz, Arbeitskräfte, Projekte, Schäden, temporäre Effekte und Kasse.

### 7. Turn abschließen

Vor `status: active` oder dem Abschluss prüfe:

- Der Modus ist nicht `open`.
- Alle `rolls` verwenden ausschließlich den gespeicherten Modus.
- Kein `result` fehlt oder liegt außerhalb des Würfelbereichs.
- Jede Konsequenz hat einen vorhandenen Rohwurf.
- Bruttoeinnahmen, Kosten und Nettogewinn sind nachvollziehbar.
- Alle Zustandsänderungen verweisen auf eine Quelle.
- `incomplete_items` ist leer, sofern der Turn abgeschlossen werden soll.
- Die zuletzt aktualisierte `last_turn_ref` zeigt auf das Turnprotokoll.

Gib zum Abschluss sichtbar aus:

- aktiven Würfelmodus
- alle Würfelergebnisse
- Bruttoeinnahmen, Kosten und Nettogewinn
- relevante Zustandsänderungen
- verbleibende offene Punkte

## Neue Wirtschaftsinhalte

Für neue Einträge:

1. Kopiere die passende Vorlage aus `Systeme/Village-Manager/Vorlagen/`.
2. Vergebe eine neue, dauerhaft eindeutige ID.
3. Halte nicht vereinbarte Werte als `null` mit `status: open`.
4. Verwende nur Kategorien aus [[Kosten-Einnahmen-Katalog]].
5. Ergänze Voraussetzungen, Effekte und Referenzen strukturiert statt als Freitext.
6. Prüfe das YAML gegen `Systeme/Village-Manager/Schema/village-manager.schema.json`.
7. Lege keinen konkreten Dorfbesitz im Stammdateneintrag an.

## Ausgabe bei Blockaden

Wenn nötige Daten fehlen, benenne sie unter `incomplete_items` und frage nur nach den tatsächlich fehlenden Entscheidungen oder Werten. Berechne keine erfundene Fortsetzung und überschreibe keine offenen Werte mit Standardwerten.
