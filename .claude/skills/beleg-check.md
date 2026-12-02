# Skill: /beleg-check
Automatische Rechnungs-Erkennung für LAOLA Buchhaltung Monat für Monat

## Was macht dieser Skill?

Liest PDF/Foto einer Rechnung und extrahiert strukturierte Daten:
- **Lieferant** (Vendor/Supplier)
- **Rechnungsnummer** (Invoice Number)
- **Datum** (Invoice Date)
- **Brutto-Betrag** (Gross Amount)
- **Netto-Betrag** (Net Amount)
- **Umsatzsteuer** (VAT: 7% oder 19%)
- **Kategorie** (Category: Lebensmittel, Getränke, Reinigung, etc.)

Dann speichert die Daten strukturiert in LAOLA Buchhaltung.

## Aufruf

```
/beleg-check [PDF-Link oder Foto-URL]
```

## Beispiel

```
/beleg-check https://drive.google.com/file/d/XXXX/view?usp=sharing
```

## Rückgabe (JSON)

```json
{
  "lieferant": "Lieferando",
  "rechnungsnummer": "RG2024001",
  "datum": "2024-04-15",
  "brutto": 125.50,
  "netto": 110.00,
  "mwst_prozent": 19,
  "mwst_betrag": 15.50,
  "kategorie": "Lebensmittel",
  "status": "ready_for_laola",
  "hinweise": "Rechnung vollständig und lesbar"
}
```

## Integration mit LAOLA

- ✅ Daten werden NICHT direkt geschrieben (du bestätigst erst)
- ✅ Format passt direkt in LAOLA-Struktur
- ✅ 7% vs 19% VAT wird automatisch erkannt
- ✅ Keine Daten-Änderungen an bestehenden LAOLA-Einträgen

## Token-Kosten

~10€/Monat bei durchschnittlicher Nutzung

---

**Status:** Skill 1 von 4 | **Priorität:** Hoch | **Deadline:** Ende April
