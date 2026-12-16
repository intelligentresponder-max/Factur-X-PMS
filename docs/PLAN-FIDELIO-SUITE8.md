# 🗺️ Plan: E-Rechnungen aus Fidelio Suite 8

Stand: 16.12.2026 · Hotel: Turmhotel Frankfurt · System: Oracle Hospitality Suite8 („Fidelio Suite 8“)

> Keine Steuer- oder Rechtsberatung. Pflichtdatum, Formate und Archiv bestätigt die Steuerberatung. Tanja gibt frei.

## 💡 Die Idee in einem Satz

Suite8 kann ab **Version 8.14** beim Check-out Rechnungsdaten als **XML-Datei** ausgeben. Diese Datei ist noch keine gültige E-Rechnung. Unser Konverter macht daraus **ZUGFeRD / Factur-X** (PDF + XML nach EN 16931), prüft sie und legt sie zum Versand und ins Archiv.

```
Fidelio Suite8 ──XML──▶ Ordner/Server ──▶ Konverter ──▶ ZUGFeRD-PDF ──▶ Prüfer ──▶ E-Mail an Firma
   (Check-out)        (geplante Aufgabe)    (Mapping)     (PDF/A-3+XML)   (EN 16931)   + Archiv
```

Quelle für die Suite8-Funktion: Oracle-Handbuch „Suite8 User Guide for E-Invoice, Release 8.14.0“ (F17629-02), https://docs.oracle.com/cd/F17277_01/docs/F17629-02.pdf

---

## 🔎 Phase 0 – Bestandsaufnahme (Tag 1–2)

Wer: André mit Ralf (Technik) und Dario (Rezeption). Ergebnis: ausgefüllte Liste.

| # | Frage | Wo nachsehen | Antwort |
|---|---|---|---|
| 0.1 | Welche Suite8-Version läuft? | In Fidelio: Menü **Hilfe → Info** (oder Startbildschirm) | |
| 0.2 | Gibt es Oracle-Support oder einen Fidelio-Partner mit Vertrag? | Ordner Verträge / Rechnung des Partners | |
| 0.3 | Ist „Billing3“ in den Einstellungen sichtbar? | Setup → Configuration → Global Settings → Billing → Billing3 | |
| 0.4 | Gibt es einen Testmandanten / eine Test-Datenbank? | Partner fragen | |
| 0.5 | Wie viele Firmenrechnungen pro Monat (über 250 €)? | Billing History, Filter Firmenprofile | |
| 0.6 | Sind bei Firmenprofilen Adresse und USt-IdNr. gepflegt? | Stichprobe 20 Profile | |
| 0.7 | Umsatz 2026 über 800.000 €? (Pflicht ab 1.1.2027) | Steuerberatung | |
| 0.8 | Welche Steuersätze kommen vor? (Logis, Frühstück, Parken, City Tax) | Artikelliste / Department Codes | |

**Weiche:**
- Version **8.14 oder neuer** → weiter mit Phase 1.
- Version **älter** → Plan B (unten).

## ⚙️ Phase 1 – Suite8 einrichten (Tag 3–5)

Wer: Fidelio-Partner oder Ralf. **Vorher Datensicherung.** Erst im Testsystem, wenn vorhanden.

Menüpfade laut Oracle-Handbuch 8.14:

1. **Schalter an:** Setup → Configuration → Global Settings → Billing → Billing3 → **XML For eInvoice** = AN.
2. **Wann erzeugen:** Im selben Fenster „Create XML When“: **Checkout** (zusätzlich Interim Bill, wenn gewünscht).
3. **Ab welchem Betrag:** „Minimum Invoice Amount“ = **250** (Grenze laut Schulung; mit Steuerberatung bestätigen).
4. **Nur Firmen:** Setup → Configuration → CRM → Membership Types → neuen Typ anlegen, Rolle **XML Export for eInvoice**. Diesen Typ allen Firmenprofilen zuordnen. In Billing3 „Only for Membership Type“ auf diesen Typ setzen.
5. **Zahlungsarten:** Setup → Configuration → Cashiering → Department Codes → bei Zahlungsarten (Typ CREDIT) **Generate eInvoice XML** einschalten.
6. **Bericht anlegen:** Miscellaneous → All Reports → 9 Miscellaneous → 90 HTML/XML Exports → New → New Binary, Name `eInvoice`. Im Html Report Designer die Dateien `eInvoice.htm` und `eInvoice.sql` aus dem Ordner `FIDELIO\HTML` der Installation einfügen. Parameter anlegen: Name `TRIGGER_PARAM`, Caption `Invoice ID`, Typ Integer.
7. **Ausgabe:** Setup → Configuration → Miscellaneous → Scheduled Tasks → neue Aufgabe:
   - Type: Report · Report definition: `eInvoice` · Export Format: XML/HTML
   - Destination: **File** (Ordner auf dem Rezeptions-PC) oder **SFTP** (Ordner auf einem kleinen Server)
   - Result File Name: `eInvoice_{:TRIGGER_PARAM}_{hoteldate}.xml`
   - Rhythm: `eInvoice`
8. **Ergebnis:** Beim Check-out erscheinen im Fenster „Folio Styles“ zwei Knöpfe: **Print & Export** und **Export**.
9. **Kontrolle:** Cashiering → Cashier Functions → Billing History → Spalte **Exported** (Y = ok, N = Fehler, NA = nicht eingerichtet). Dort lässt sich auch erneut exportieren.

Zusätzlich: Jede Rechnung auch als **PDF** in einen Ordner drucken (PDF-Drucker), Dateiname mit Rechnungsnummer. Das PDF ist die „Hülle“ für ZUGFeRD.

## 🔁 Phase 2 – Konverter bauen (Tag 5–9)

Wer: Claude (Code) + André, Prüfung durch Samuel.

1. **Beispiel holen:** 3 Test-XML aus Phase 1, **anonymisiert** (Namen, Adressen, E-Mails ersetzen). Echte Gästedaten nie ins Repo.
2. **Mapping:** Agent `fidelio-mapper` ordnet die Felder zu → `docs/MAPPING.md` und `mapping.yaml`.
3. **Programm (Python):**
   - Ordner beobachten (neue `eInvoice_*.xml`)
   - Suite8-XML lesen → Daten nach `mapping.yaml` übernehmen
   - XML im Format **UN/CEFACT CII, Profil EN 16931** erzeugen
   - passendes PDF suchen (gleiche Rechnungsnummer) → in **PDF/A-3** umwandeln und XML einbetten = ZUGFeRD / Factur-X
   - Ergebnis in `ausgang/`, Fehler in `fehler/` mit Grund
4. **Bausteine (frei verfügbar, vor Einsatz prüfen):** Python-Bibliothek `factur-x` (Einbetten), Mustangproject oder KoSIT-Validator (Prüfen).

## ✅ Phase 3 – Testen (Tag 9–11)

Agent `einvoice-pruefer` prüft jede Testrechnung. Mindestens diese 10 Fälle:

| # | Fall | Worauf achten |
|---|---|---|
| T1 | Firma, 1 Nacht, nur Logis | 7 % richtig |
| T2 | Logis + Frühstück | Aufteilung 7 % / 19 % |
| T3 | Mehrere Nächte, Leistungszeitraum | Start- und Enddatum |
| T4 | Anzahlung vorab | Anzahlung abgezogen |
| T5 | Storno / Gutschrift | Bezug auf Originalrechnung |
| T6 | Split-Rechnung (Firma + Privat) | nur Firmenteil als E-Rechnung |
| T7 | Firma im Ausland (EU) | USt-IdNr., Hinweis Steuerberatung |
| T8 | Parken / Minibar / Extras | Steuersatz je Artikel |
| T9 | Kreditkarte vs. Überweisung | Zahlungsart |
| T10 | Rechnung unter 250 € | keine E-Rechnung nötig |

Bestanden: Validator ohne Fehler **und** Steuerberatung hat 3 Beispiele gesehen.

## 📤 Phase 4 – Versand und Archiv (Tag 11–13)

- Versand: E-Mail an die Rechnungsadresse der Firma (Feld im Firmenprofil pflegen).
- Archiv: E-Rechnungen unverändert und im Originalformat aufbewahren (8 Jahre laut Recherche, mit Steuerberatung bestätigen). Ordner allein reicht meist nicht: revisionssicheres Archiv oder DATEV-Weg mit der Buchhaltung klären.

## 🚀 Phase 5 – Live und Wache (ab Tag 14)

- Live erst nach Freigabe durch Tanja.
- Agent `einvoice-wache` prüft täglich: neue XML ohne ZUGFeRD? Fehlerordner leer? Billing History „N“?
- Erste 4 Wochen: jede E-Rechnung kurz von Rezeption gegenprüfen (Stichprobe).

---

## 🅱️ Plan B – Version älter als 8.14

1. **Update:** Partner nach Angebot für Update auf 8.14 fragen (schnellster sauberer Weg).
2. **Dienstleister:** Fertige Anbieter wandeln PDF-Rechnungen um (Liste z. B. IHK-Marktübersicht E-Rechnung). Kosten pro Rechnung vergleichen.
3. **PDF auslesen (nur Notlösung):** Text aus dem Fidelio-PDF lesen und umwandeln. Fehleranfällig bei Layout-Änderungen. Nicht für Dauerbetrieb.
4. **Systemwechsel:** Neues PMS mit eingebauter E-Rechnung. Großes Projekt, Entscheidung der Geschäftsführung.

## 💶 Monetarisierung (nach erfolgreichem Betrieb im Turmhotel)

- Paket „Suite8 E-Rechnung“ für andere Hotels mit Fidelio Suite 8: Einrichtung (Phase 0–3) als Festpreis, Konverter + Wache als Monatsgebühr.
- Schulungs-App (Repo E-Rechnung) als Zusatz für das Personal.
- Anbieter: ASGlobal. Immer mit Hinweis: keine Steuerberatung.

## ❓ Offene Fragen

- Welche Spalten liefern die Suite8-Sichten (V8_EEI_…)? Oracle dokumentiert sie nicht → Beispiel-XML nötig.
- Erzeugt die Standard-Vorlage `eInvoice.htm` schon ein Format nahe an EN 16931 oder ein eigenes Oracle-Format?
- Wer im Hotel ist Ansprechpartner für Fidelio-Partner und Updates?
