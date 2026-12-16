# 🔗 Mapping: Suite8 → EN 16931 (Vorlage)

Wird vom Agenten `fidelio-mapper` ausgefüllt, sobald eine anonymisierte Beispiel-XML vorliegt.
Spalte „Suite8-Quelle“: Sicht laut Oracle-Handbuch 8.14 (Spaltennamen dort nicht dokumentiert → aus Beispiel ablesen).

| BT | Pflichtfeld (EN 16931) | Vermutete Suite8-Quelle | Feld im Beispiel | Status |
|---|---|---|---|---|
| BT-1 | Rechnungsnummer | V8_EEI_FOLIO_DOC | | offen |
| BT-2 | Rechnungsdatum | V8_EEI_FOLIO_DOC | | offen |
| BT-3 | Rechnungsart (380 Rechnung / 381 Gutschrift) | V8_EEI_FOLIO_DOC | | offen |
| BT-5 | Währung | V8_EEI_FOLIO_TOT | | offen |
| BT-27 | Name Hotel (Verkäufer) | V8_EEI_FOLIO_CFG | | offen |
| BT-31 | USt-IdNr. Hotel | V8_EEI_FOLIO_CFG | | offen |
| BT-35–40 | Anschrift Hotel | V8_EEI_FOLIO_CFG | | offen |
| BT-44 | Name Firma (Käufer) | V8_EEI_FOLIO_DOC / _RES | | offen |
| BT-48 | USt-IdNr. Firma | Profil / Membership | | offen |
| BT-50–55 | Anschrift Firma | V8_EEI_FOLIO_DOC | | offen |
| BT-73/74 | Leistungszeitraum (Anreise/Abreise) | V8_EEI_FOLIO_RES / _ARR | | offen |
| BG-25 | Positionen (Artikel, Menge, Preis) | V8_EEI_FOLIO_REV / _ART | | offen |
| BT-151/152 | Steuerkategorie und -satz je Position | V8_EEI_FOLIO_POS_TAX_DET | | offen |
| BG-23 | Steueraufschlüsselung je Satz | V8_EEI_FOLIO_POS_TAX_SUM | | offen |
| BT-106 | Summe Positionen netto | V8_EEI_FOLIO_TOT | | offen |
| BT-109 | Gesamt netto | V8_EEI_FOLIO_TOT | | offen |
| BT-110 | Summe Umsatzsteuer | V8_EEI_FOLIO_TOT | | offen |
| BT-112 | Gesamt brutto | V8_EEI_FOLIO_TOT | | offen |
| BT-113 | Bereits gezahlt (Anzahlung) | V8_EEI_FOLIO_PAY | | offen |
| BT-115 | Zahlbetrag | V8_EEI_FOLIO_TOT / _PAY | | offen |
| BT-81 | Zahlungsart | V8_EEI_FOLIO_PAY | | offen |
| BT-25 | Bezug Originalrechnung (bei Gutschrift) | V8_EEI_FOLIO_DOC | | offen |

Regel: Was nicht sicher zugeordnet ist, bleibt „offen“. Nie raten.
