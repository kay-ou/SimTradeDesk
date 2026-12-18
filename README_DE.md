# SimTradeDesk

[English](./README.md) | [简体中文](./README_CN.md) | **Deutsch** | [繁體中文（台灣）](./README_TW.md) | [繁體中文（香港）](./README_HK.md)

SimTradeDesk ist die dedizierte Desktop-Edition von SimTradeLab und bietet eine schnelle, sichere und vollständig lokale Umgebung für Strategieentwicklung, Backtesting, Simulation und Broker-seitige Bereitstellung. Es baut auf dem Open-Source-Kern SimTradeLab auf und bietet ein professionelles Desktop-Erlebnis in kommerzieller Qualität.

> **Kein Python. Keine Umgebungseinrichtung. Einfach herunterladen, installieren und Strategien entwickeln.**

## Funktionen

- **PTrade-kompatible API** — 46 Kern-APIs; Strategien laufen identisch auf PTrade und lokal
- **Strategie-Editor** — Autovervollständigung und Syntaxhervorhebung für PTrade-API
- **Backtesting** — A-Aktien-Historiendaten mit Echtzeit-Log-Streaming
- **Parameteroptimierung** — Hyperparametersuche mit Walk-Forward-Validierung (Optimierungs- + Haltezeitraum)
- **Ergebnisvisualisierung** — Eigenkapitalkurven, Drawdown-Charts, Handelshistorie und Schlüsselkennzahlen
- **Backtest-Vergleich** — NAV-Kurven überlagern mit Zeitachsenausrichtung und Kennzahlentabellen
- **Versionshistorie** — Automatische Strategie-Snapshots mit Diff-Ansicht und Ein-Klick-Wiederherstellung
- **CSV-/PNG-Export** — Datentabellen und Charts exportieren
- **Integriertes Terminal** — Kommandozeile für schnelles Debugging
- **Mehrsprachige Oberfläche** — Vereinfachtes Chinesisch / Englisch / Deutsch / Traditionelles Chinesisch (Taiwan, `zh-TW`) / Traditionelles Chinesisch (Hongkong, `zh-HK`)
- **Plattformübergreifend** — Windows, macOS, Linux

## Demo

[![Workspace-Vorschau](screenshot/workflows/de/strategy-flow.gif)](screenshot/workflows/de/strategy-flow.gif)

[Interaktiven Workspace ausprobieren ↗](https://simtrade.cc.cd/#workflow) · [SimTradeDesk herunterladen](https://github.com/kay-ou/SimTradeDesk/releases/latest)

## Praktische Abläufe

### Von der Idee zum Backtest

Regionales Beispiel wählen → Parameter ändern → speichern und starten → Rendite, Drawdown und Handelsdetails prüfen.

| Strategie ohne Code erstellen | Einen Trade nachvollziehen |
| :---: | :---: |
| [![Strategie ohne Code erstellen](screenshot/workflows/de/lowcode-flow.gif)](screenshot/workflows/de/lowcode-flow.gif) | [![Einen Trade nachvollziehen](screenshot/workflows/de/trade-replay.gif)](screenshot/workflows/de/trade-replay.gif) |
| Aktienuniversum wählen, Filter und Rangfolge festlegen, Positionen und Risiko einstellen, dann prüfen und testen. | Eine Handelszeile anklicken, um den Kerzenchart mit Kauf-/Verkaufsmarkierungen und Volumen zu öffnen. |

Die Low-Code- und Trade-Beispiele verwenden A-Aktien. Alle Demonstrationen nutzen Beispieldaten.

Weiter verbessern:

- [Optimierungs- und Holdout-Validierung](screenshot/de/optimizier.png)
- [Versionen speichern, vergleichen und wiederherstellen](screenshot/de/verion_diff.png)

## Screenshots

Die Screenshots zeigen die aktuelle Desktop-Oberfläche mit Beispieldaten. Bilder anklicken, um sie in voller Größe zu öffnen.

[![Strategie-Workspace](screenshot/de/main.png)](screenshot/de/main.png)

| Low-Code-Strategien · A-Aktien | Rendite & Risiko |
| :---: | :---: |
| [![Low-Code-Strategien · A-Aktien](screenshot/de/lowcode.png)](screenshot/de/lowcode.png) | [![Rendite & Risiko](screenshot/de/results.png)](screenshot/de/results.png) |

| Dunkler Workspace | Parameteroptimierung |
| :---: | :---: |
| [![Dunkler Workspace](screenshot/de/dark_mode.png)](screenshot/de/dark_mode.png) | [![Parameteroptimierung](screenshot/de/optimizier.png)](screenshot/de/optimizier.png) |

<details>
<summary>Weitere Workspace-Ansichten</summary>

| Backtests vergleichen | Handelsdetails |
| :---: | :---: |
| [![Backtests vergleichen](screenshot/de/NAV_overlay.png)](screenshot/de/NAV_overlay.png) | [![Handelsdetails](screenshot/de/trade_details.png)](screenshot/de/trade_details.png) |

| Datenverwaltung | Versionsvergleich |
| :---: | :---: |
| [![Datenverwaltung](screenshot/de/data_management.png)](screenshot/de/data_management.png) | [![Versionsvergleich](screenshot/de/verion_diff.png)](screenshot/de/verion_diff.png) |

| Einstellungen & Märkte | Anmelden |
| :---: | :---: |
| [![Einstellungen & Märkte](screenshot/de/user_settings.png)](screenshot/de/user_settings.png) | [![Anmelden](screenshot/de/Login.png)](screenshot/de/Login.png) |

[![Integriertes Terminal](screenshot/de/terminal.png)](screenshot/de/terminal.png)

</details>

## Download

Vorgefertigte Installationsdateien finden Sie auf der [Releases](https://github.com/kay-ou/SimTradeDesk/releases)-Seite.

| Plattform | Datei |
| --------- | ----- |
| Windows | `SimTradeDesk-Setup-x.y.z.exe` |
| macOS | `SimTradeDesk-x.y.z.dmg` |
| Linux | `SimTradeDesk-x.y.z-linux.AppImage` / `.deb` |

## Produktstufen

| Funktion | Basic | Premium |
| --- | :---: | :---: |
| Strategiebearbeitung & Backtesting | ✓ | ✓ |
| Backtest-Historie & Wiederherstellung | ✓ | ✓ |
| Versionshistorie & Diff | ✓ | ✓ |
| Mehrsprachig & Themes | ✓ | ✓ |
| Parameteroptimierung | | ✓ |
| Backtest-Vergleich | | ✓ |
| Handelsdetail-Tabelle | | ✓ |
| Datenexport (CSV / PNG) | | ✓ |
| Historiensuche | | ✓ |
| Integriertes Terminal | | ✓ |

Neue Benutzer erhalten eine **30-tägige Premium-Testversion** bei der Registrierung.

## Empfehlungsprogramm

Teile deinen Empfehlungscode mit Freunden. Sie erhalten **¥10 Rabatt** auf den ersten Monat, und du erhältst eine Provision bei jeder Zahlung — automatisch deinem Kontoguthaben gutgeschrieben.

## Changelog

Siehe [CHANGELOG.md](./CHANGELOG.md).

## Feedback & Probleme

Fehler gefunden oder Feature-Wunsch? Bitte öffnen Sie ein [Issue](https://github.com/kay-ou/SimTradeDesk/issues).

## Lizenz

Proprietär. Alle Rechte vorbehalten — Kontakt: kayou@duck.com.
