# 🧾 Factur-X-PMS

Wandelt Rechnungen aus dem Hotelprogramm (PMS) in E-Rechnungen um.
Erstes Ziel: **Oracle Hospitality Suite8 (Fidelio Suite 8)** im Turmhotel Frankfurt.

Ergebnis je Rechnung: **ZUGFeRD / Factur-X** (ein PDF mit eingebetteten XML-Daten nach EN 16931), geprüft, verschickt und archiviert.

> Hinweis: Das ist ein Technik-Projekt, keine Steuer- oder Rechtsberatung. Vor dem Live-Betrieb prüfen Steuerberatung und Geschäftsführung.

## 📂 Aufbau

| Datei | Inhalt |
|---|---|
| `docs/PLAN-FIDELIO-SUITE8.md` | Konkreter Plan in 6 Phasen, mit Menüpfaden in Suite8 |
| `docs/ROUTINE-EINVOICE.md` | Routine: Einrichten, täglicher Ablauf, Fehlerfälle |
| `docs/MAPPING.md` | Zuordnung Suite8-Daten → Pflichtfelder EN 16931 (Vorlage) |
| `.claude/agents/` | Drei Agenten: Mapper, Prüfer, Wache |
| `CLAUDE.md` | Regeln für Claude in diesem Repo |

## 🚦 Stand (16.12.2026)

- Plan, Routine, Mapping-Vorlage und Agenten angelegt.
- **Nächster Schritt:** Fidelio-Version im Hotel prüfen (Phase 0). Ohne Version 8.14 oder neuer gibt es den XML-Export nicht.
- Der Konverter (Programm) entsteht, sobald eine **anonymisierte Beispiel-XML** aus Suite8 vorliegt.
