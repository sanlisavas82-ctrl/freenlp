# Skill: /daten-audit
Verifikations- und Audit-Skill für LAOLA Buchhaltung Monat für Monat

## Was macht dieser Skill?

Prüft LAOLA-Daten auf Vollständigkeit, Konsistenz und erzeugt Monthly Verification PDFs:
- Sind alle Belege vollständig vorhanden?
- Welche Rechnungen haben keine Fotos?
- Welche Fotos haben keine Rechnungs-Zuordnung?
- Duplikate/Inkonsistenzen finden
- **Generiert PDF-Report für Bestätigung**

## Aufruf

```
/daten-audit [Monat] [Jahr] [--pdf]
```

## Beispiel

```
/daten-audit Januar 2024 --pdf
```

## Rückgabe (JSON)

```json
{
  "monat": "Januar",
  "jahr": 2024,
  "audit_datum": "2024-02-01",
  "gesamt_rechnungen": 25,
  "rechnungen_mit_fotos": 24,
  "rechnungen_ohne_fotos": 1,
  "fotos_ohne_rechnung": 0,
  "duplikate_gefunden": 0,
  "fehler": [],
  "warnungen": [
    "Rechnung RG2024001 hat kein Foto"
  ],
  "status": "ready_for_steuerberater",
  "pdf_link": "https://drive.google.com/file/d/XXXX/view",
  "pdf_inhalt": {
    "monatssummary": true,
    "beleg_liste": true,
    "fehlende_items": true,
    "konsistenz_check": true
  }
}
```

## PDF-Report enthält

✅ Monatliche Zusammenfassung (Jan-Mai 2024)
✅ Alle Belege: Rechnungsnummer, Lieferant, Betrag
✅ Fehlende/Unvollständige Einträge
✅ Bank-Match Status (bezahlt/offen)
✅ Lagerbestand Check
✅ Unterschrift/Freigabe-Feld für Steuerberater

## Integration mit LAOLA

- ✅ Nur Prüfung, keine Änderungen
- ✅ Zeigt Probleme deutlich auf
- ✅ PDF exportierbar für Steuerberater
- ✅ Monatliche Reports für Archiv

## Token-Kosten

~3€/Monat bei durchschnittlicher Nutzung

---

**Status:** Skill 4 von 4 | **Priorität:** Hoch | **Deadline:** Ende Mai

**Verwendung:** Nach jedem Monat `/daten-audit [Monat] [Jahr] --pdf` ausführen
