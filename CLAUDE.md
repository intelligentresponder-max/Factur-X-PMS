# CLAUDE.md – Factur-X-PMS

Zuerst die SUPER-REGEL im tools-Repo lesen (https://github.com/intelligentresponder-max/tools/blob/main/SUPER-REGEL.md). Sie gilt über allem.

## Worum es geht
Rechnungen aus Oracle Hospitality Suite8 (Fidelio Suite 8) in ZUGFeRD / Factur-X (EN 16931) umwandeln, prüfen, versenden, archivieren.
Plan: `docs/PLAN-FIDELIO-SUITE8.md` · Routine: `docs/ROUTINE-EINVOICE.md` · Mapping: `docs/MAPPING.md`.

## Regeln
- Sprache: Deutsch (Doku, Commits, Ausgaben für André).
- Arbeit auf Zweig + Entwurf-PR. André sagt „merge“.
- **Keine echten Gäste- oder Firmendaten** im Repo. Testdaten nur erfunden oder anonymisiert, Ordner `beispiele/` mit Präfix `ANON_`.
- Mapping nie raten: Unsicheres bleibt „offen“ in `docs/MAPPING.md`.
- Keine Steuer- oder Rechtsberatung. Bei Steuerfragen Hinweis „[StB] prüfen“.
- Programmiersprache für den Konverter: Python 3, wenige Abhängigkeiten, läuft auf Windows (Rezeptions-PC).

## Agenten (`.claude/agents/`)
- `fidelio-mapper` – Beispiel-XML lesen, Mapping vorschlagen
- `einvoice-pruefer` – erzeugte E-Rechnungen prüfen
- `einvoice-wache` – tägliche Kontrolle der Ordner, kurzer Bericht
