# Status gegenüber den BMA-Vorgaben

Stand: 2026-12-07 (nach AAR 3). Abgleich mit `docs/vorgaben/bma_vorgaben.md` und dem Doku-Entwurf «Maschine gegen Markt» (Kap. 1 fertig, Kap. 2–8 Gerüst). Neu prüfen mit `/status`.
✅ erledigt · 🟡 teilweise · ❌ offen. Geprüft wurde, was im Repo liegt. Konzept (25.10.) und Doku liegen ausserhalb des Repos.

## Nächste Termine

| Datum | Abgabe / Anlass |
|---|---|
| Mi 13.01.2027 | 4. AAR |
| **So 07.02.2027, 23:59** | **Schlussabgabe** (Doku PDF + Word, Prozessunterlagen, Deklaration, Produkt) |
| nach den Sportferien | Präsentation + Diskussion (alle müssen alles erklären können) |

## Produkt: wo stehen wir in den 7 Phasen (Doku Kap. 1.3)?

| Phase | Stand | Was konkret |
|---|---|---|
| 1 Recherche | ✅ | Deep Research, Quellen in `docs/quellen.md` (noch nicht alle geprüft) |
| 2 Spezifikation | ✅ | Metaprompts A/B, `CLAUDE.md`, `config/*.yaml`, `docs/entscheidungen.md` |
| 3 Umsetzung mit KI | ✅ | Tag `v0.1-ki-unreviewed`: Daten, Backtester, S1–S4, Ensemble (= «Bot»), Optimierung, Marktphasen, Dashboard, 94 Tests grün |
| 3b Naiv-Version (Teilfrage 3) | 🟡 | `../naiv test/backtest.py` existiert (nur S1, 58 Zeilen), liegt aber **ausserhalb des Repos**, Prompt-Wortlaut C fehlt |
| 4 Review | ❌ | Team-Review mit `docs/review_checkliste.md` noch nicht gemacht (Fehlerlog: 2 Einträge, beide von der KI selbst) |
| 5 Einfrieren | ❌ | Noch kein Freeze-Tag |
| 6 Out-of-Sample-Test | ❌ | `scripts/run_oos.py` bereit, nie ausgeführt (`docs/oos_runs.log` leer) |
| 7 Auswertung | 🟡 | IS-Auswertung fertig; für Teilfrage 2 und 3 fehlen Auswertungen, Dashboard-Seite «Out-of-Sample» ist Platzhalter |

## Was das Produkt pro Frage schon liefert

| Frage (Doku Tab. 1/2) | Messgrösse | Stand |
|---|---|---|
| Leitfrage | Sharpe + Max DD, Bot (= Ensemble optimiert) vs. Buy & Hold, OOS 2023–2025 | 🟡 wird von `run_oos.py` berechnet, aber noch nicht ausgeführt |
| Teilfrage 1 Marktphase | Rendite, Sharpe, Max DD pro Bull/Bear | 🟡 IS fertig; OOS kommt automatisch mit `run_oos.py` |
| Teilfrage 2 Parameter | Sharpe-Degradation = Sharpe OOS − Sharpe IS (optimierte Parameter) | ❌ Tabelle/Grafik fehlt noch |
| Teilfrage 3 KI-Code | Fehler pro Kategorie, naiv vs. PARK-F; Δ Sharpe/Δ Max DD pro Fix | ❌ braucht Review beider Versionen + Auswertung des Fehlerlogs |

## Fahrplan Produkt bis zur Abgabe (Vorschlag)

Reihenfolge ist zwingend: alles, was die Auswertung braucht, **vor** dem Einfrieren bauen, damit der OOS-Test nur einmal läuft.

| Bis | Schritt | Wer |
|---|---|---|
| 13.12. | Offene Entscheide klären: E20 (Schlussgebühr), E25 (DSR 100 vs. 400), Grid-Ränder S3/S4 | Team |
| 13.12. | Naiv-Version + Prompt C ins Repo (`naiv/`, `docs/prompts/C_naiv.md`) | Team + Claude |
| 13.12. | Auswertung ergänzen: Degradationstabelle (TF2), Fehlerlog-Auswertung naiv vs. PARK-F (TF3), Dashboard-Seite «Ergebnisse» nach Leitfrage/TF1–3 | Claude |
| 20.12. | **Team-Review** beider Versionen mit derselben Checkliste; jeder Fehler → Fehlerlog mit Sharpe/Max DD vorher/nachher; Fix in eigenem Commit `fix(review): …` | Team (jede Person einen Teil) |
| 20.12. | Optional zusätzlich KI-Audit (Metaprompt D, `gefunden_durch = ki_audit`) | Claude |
| 22.12. | **Einfrieren:** Tag `v1.0-frozen`, danach keine Parameter-/Code-Änderung mehr | Team |
| 22.12. | **OOS-Test einmal** ausführen (`BMA_ALLOW_OOS=1`), Resultate committen | Team gemeinsam |
| 10.01. | Fotostrecke aller Phasen (Dashboard, Heatmaps, Review-Fixes, OOS) | Team |
| ab 13.01. | Doku Kap. 4–6 schreiben, Kap. 2–3 parallel | alle |

## Dokumentation (laufend)

| | Punkt | Begründung |
|---|---|---|
| 🟡 | Arbeitsjournal | Letzter Eintrag 20.10.; Projektwoche bis AAR 3 nachtragen; Spalte «wer» bei Repo-Einträgen offen |
| 🟡 | Prompt-Sammlung im Wortlaut | Wortlaut Metaprompt A–E fehlt (`docs/prompts/` nur Platzhalter) |
| ✅ | KI-Fehlerlog angelegt | Inhalt kommt mit dem Review |
| 🟡 | Entscheide bestätigt | 4 von 32 (E2, E7, E19, E22) |
| 🟡 | Quellen geprüft | Doku Kap. 1 zitiert Quellen, die in `docs/quellen.md` teils ungeprüft sind |
| 🟡 | Fotostrecke | nur Phase Umsetzung |
| 🟡 | Deklaration | Entwurf vorhanden |
| ❌ | Rollen (Zeit, Raster, Wegleitung, KI, Deklaration) | in `bma_vorgaben.md` noch «?» |

## Schlussabgabe (07.02.2027)

| | Punkt | Begründung |
|---|---|---|
| 🟡 | Schriftliche Dokumentation | Titelblatt, Inhaltsverzeichnis, Kap. 1 fertig; Kap. 2–6, Vorwort, Abstract offen |
| 🟡 | Prozessunterlagen | Journal + Export bereit; Einzelreflexionen fehlen |
| 🟡 | Deklaration | Entwurf |
| 🟡 | Produkt | läuft (In-Sample); Review, Einfrieren, OOS fehlen |
