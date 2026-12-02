# Skill: /konto-abgleich
Automatischer Bankabgleich für LAOLA Buchhaltung Monat für Monat

## Was macht dieser Skill?

Vergleicht Bank-CSV mit LAOLA-Rechnungen und findet automatisch Zahlungs-Matches:
- Liest Bank-Transaktionen (CSV-Import)
- Vergleicht mit LAOLA-Rechnungen (Betrag + Datum)
- **Markiert Status:** 
  - ✅ bezahlt (Payment matched)
  - ⚠️ teilweise (Partial payment)
  - ❌ offen (Still outstanding)
- Listet auf: Welche Rechnungen haben noch keine Zahlung?

## Aufruf

```
/konto-abgleich [Bank-CSV-Link] [Monat] [Jahr]
```

## Beispiel

```
/konto-abgleich https://drive.google.com/file/d/XXXX/view April 2024
```

## Rückgabe (JSON)

```json
{
  "monat": "April",
  "jahr": 2024,
  "bank_transaktionen": 15,
  "laola_rechnungen": 12,
  "matches": {
    "bezahlt": 10,
    "teilweise": 1,
    "offen": 1
  },
  "offene_rechnungen": [
    {
      "lieferant": "Amazon",
      "betrag": 89.99,
      "datum": "2024-04-10",
      "status": "offen"
    }
  ],
  "unzugeordnete_zahlungen": [
    {
      "betrag": 50.00,
      "datum": "2024-04-20",
      "referenz": "Ref123"
    }
  ]
}
```

## Integration mit LAOLA

- ✅ Automatische Zuordnung (Betrag + Datum-Matching)
- ✅ Keine Daten-Überschreibung
- ✅ Markiert nur Status, löscht nichts
- ✅ Zeigt Differenzen deutlich auf

## Token-Kosten

~8€/Monat bei durchschnittlicher Nutzung

---

**Status:** Skill 2 von 4 | **Priorität:** Hoch | **Deadline:** Ende April
