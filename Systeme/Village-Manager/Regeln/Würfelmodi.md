---
id: system.village-manager.dice-modes
schema: village-manager/document-v1
kind: system-rules
name: Würfelmodi
version: 1
status: active
---

# Würfelmodi

## Grundregel

Der Würfelmodus wird genau einmal zu Beginn jedes Dorfturns festgelegt. Gültige Werte sind `automatic` und `manual`. `open` ist ausschließlich der Zustand vor der Auswahl.

Der aktive Modus gilt für sämtliche Zufallswürfe des Turns. Eine Mechanik darf den Modus nicht umgehen. Neue Zufallsmechaniken verwenden dieselbe zentrale Roll-Anforderung und damit automatisch den aktiven Modus.

## Auswahlablauf

1. Den aktiven Dorfturn ermitteln.
2. Prüfen, ob `dice_mode.value` bereits `automatic` oder `manual` ist.
3. Ist der Wert `open`, den Spieler gezielt nach dem Modus fragen und auf seine Antwort warten.
4. Den gewählten Wert zusammen mit `selected_at` und `player_selection` im Turnprotokoll speichern.
5. Den aktiven Modus sichtbar ausgeben.
6. Den Wert bis zum Turnende nicht ändern.

## Automatischer Modus

Der Agent würfelt alle erforderlichen Ergebnisse selbst, einschließlich:

- monatlicher W6-Ereignisprüfungen
- W20-Ereignisbestimmungen
- später ergänzter Zufallswürfe

Ein automatischer Wurf muss von einer realen kryptografischen Zufallsquelle stammen, z. B. `secrets.randbelow(<Seitenzahl>) + 1` in Python oder `crypto.randomInt(1, <Seitenzahl> + 1)` in Node.js. Vorherige Ergebnisse, bevorzugte Ergebnisse oder manuelle Auswahl dürfen nicht als Zufallswert verwendet werden.

Der Agent wartet nicht auf den Spieler, führt alle fälligen Roll-Anforderungen vollständig aus und protokolliert jeden Wurf unmittelbar.

## Manueller Modus

1. Den benötigten Würfeltyp und Zweck bestimmen.
2. Den Spieler einmalig um dieses konkrete Ergebnis bitten.
3. Auf die Eingabe warten.
4. Das Ergebnis gegen die Seitensumme des angegebenen Würfels prüfen.
5. Das Ergebnis unverändert übernehmen und protokollieren.
6. Erst danach den nächsten erforderlichen Würfel anfordern.

Im manuellen Modus darf der Agent weder würfeln noch Ergebnisse erfinden, ableiten, normieren oder durch eine Annahme ersetzen. Ungültige, fehlende oder widersprüchliche Eingaben werden zurückgewiesen und erneut angefordert.

## Einheitliche Roll-Anforderung

Jede Mechanik erzeugt unabhängig vom Modus dieselbe Anforderung:

```yaml
id: roll.<laufende-nummer>
period_or_phase: "<Monat oder Spielabschnitt>"
purpose: "<Zweck>"
die: d6
minimum: 1
maximum: 6
```

Der ausführende Modus wird erst danach auf diese Anforderung angewandt. Dadurch bleiben neue Ereignisse und spätere Mechaniken automatisch an den Turnmodus gebunden.

## Einheitliches Protokoll

Jeder abgeschlossene Wurf erhält unabhängig vom Modus:

```yaml
id: roll.<laufende-nummer>
period_or_phase: "<Monat oder Spielabschnitt>"
purpose: "<Zweck>"
die: d6
result: 0
source: automatic
rolled_at: "<Zeitstempel>"
consequence: "<aus dem Ergebnis abgeleitete Konsequenz>"
```

Das Beispiel für `result` ist kein gültiger Wurf; reale Einträge müssen im Bereich des jeweiligen Würfels liegen.

`result` ist ausschließlich der Rohwert. `consequence` enthält Tabellenbezug, Entscheidung oder mechanische Folge. Eine nachträgliche Änderung des Rohwerts ist unzulässig.

## Unvollständigkeit

Ein Dorfturn darf nicht als abgeschlossen gelten, wenn:

- der Modus `open` ist,
- ein erforderlicher Wurf fehlt,
- ein manuelles Ergebnis außerhalb des Würfelbereichs liegt,
- im Turn mehrere Modi auftreten,
- eine Konsequenz vor dem vollständigen Rohwert berechnet wurde.

Fehlende Ergebnisse werden unter `incomplete_items` benannt; sie werden nicht durch Standardwerte ersetzt.
