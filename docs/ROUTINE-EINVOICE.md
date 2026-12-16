# 🔁 ROUTINE: E-Rechnung aus Fidelio Suite 8

Gilt zusammen mit der SUPER-REGEL (tools-Repo). Kurzform für André, Rezeption und Claude.

## 🧭 Auslöser

| Signal | Bedeutung |
|---|---|
| „E-RECHNUNG START“ | Claude lädt dieses Repo, liest PLAN + MAPPING, sagt in welcher Phase wir stehen |
| „E-RECHNUNG CHECK“ | Agent `einvoice-wache` läuft, kurzer Bericht |
| „E-RECHNUNG TEST“ | Agent `einvoice-pruefer` prüft neue Testrechnungen |

## 🛠️ A – Einmalig einrichten (siehe PLAN, Phase 0–1)

1. Version in Fidelio prüfen: **Hilfe → Info**. Ergebnis an Claude schicken.
2. Partner/Ralf richtet XML-Export ein (Menüpfade im PLAN, Phase 1). Vorher Datensicherung.
3. Ordner anlegen (am PC mit Fidelio):
   ```
   C:\E-Rechnung\eingang     ← Fidelio legt XML ab
   C:\E-Rechnung\pdf         ← Fidelio druckt PDF hierhin
   C:\E-Rechnung\ausgang     ← fertige ZUGFeRD-Rechnungen
   C:\E-Rechnung\fehler      ← Probleme, mit Grund
   C:\E-Rechnung\archiv      ← nur bis das richtige Archiv steht
   ```
4. Drei Testrechnungen machen (Testprofil „Testfirma GmbH“), XML **anonymisiert** an Claude geben.

## ☀️ B – Täglicher Ablauf (Rezeption, ab Live-Start)

1. Check-out einer Firma: im Fenster „Folio Styles“ **Print & Export** drücken (nicht nur „Print“).
2. Fertig. Der Konverter macht den Rest.
3. Spätschicht: Ordner `fehler` ansehen. Leer = gut. Nicht leer = Zettel an Dario.

## 🌙 C – Tägliche Kontrolle (Agent `einvoice-wache`)

- Jede XML in `eingang` hat eine ZUGFeRD-Datei in `ausgang`.
- `fehler` ist leer.
- In Fidelio Billing History: keine Rechnung mit **Exported = N**.
- Bericht: 3 Zeilen (ok / Warnung / Fehler) an André.

## 🚑 D – Fehlerfälle

| Problem | Ursache meistens | Lösung |
|---|---|---|
| Kein „Export“-Knopf beim Check-out | Profil ohne Membership-Typ oder Betrag unter Minimum | Firmenprofil: Membership-Typ „XML Export for eInvoice“ zuordnen |
| Billing History zeigt N | Ordner/Server nicht erreichbar | Ordner prüfen, dann in Billing History erneut **Export** |
| Datei in `fehler`: „USt-IdNr. fehlt“ | Firmenprofil unvollständig | Profil ergänzen, Rechnung neu exportieren |
| Datei in `fehler`: „kein PDF“ | PDF nicht gedruckt | PDF mit gleicher Rechnungsnummer nachdrucken |
| Validator meldet Summenfehler | Mapping falsch | Claude: „E-RECHNUNG TEST“, Mapping anpassen |

## 🔒 E – Regeln

- Echte Gäste- und Firmendaten **nie** ins Repo oder in einen Chat. Nur anonymisierte Beispiele.
- Keine Änderung an Fidelio ohne Datensicherung.
- Live-Betrieb nur nach Freigabe durch Tanja und Steuerberatung.
- Ersetztes nie löschen, sondern ins Archiv.
