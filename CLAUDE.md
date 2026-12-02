# FreeNLP + LAOLA Buchhaltung Integration
**Small Business Plugin für deutsche Rechnungsverwaltung**

---

## 🎯 Projekt-Übersicht

Erweiterung von LAOLA Buchhaltung Monat für Monat mit **4 fokussierten Claude Skills**:

1. **`/beleg-check`** – Rechnungs-Erkennung (PDF/Foto → strukturierte Daten)
2. **`/konto-abgleich`** – Bankabgleich (Bank-CSV ↔ LAOLA-Rechnungen)
3. **`/google-drive-sorter`** – Fotoarchiv-Automatisierung (Drive-Strukturierung + Verlinkung)
4. **`/daten-audit`** – Monats-Verifikation (Vollständigkeitsprüfung + PDF-Reports)

---

## ⚠️ KRITISCHE REGELN

### LAOLA-Datenschutz
- ✅ **KEINE Änderungen** an bestehenden LAOLA-Daten
- ✅ **NUR Erweiterungen** – neue Einträge hinzufügen
- ✅ **NUR Lesen** von existierenden Datensätzen
- ❌ **NICHT löschen/überschreiben** – Daten-Integrität ist kritisch

### Verifikation VOR Deployment
- ✅ Alle Skills müssen mit Fable 5.2 (highest reasoning) reviewed werden
- ✅ Firecrawl prüft LAOLA-Struktur vor Skill-Integration
- ✅ Benutzer gibt Freigabe = dann erst Implementierung

### Monthly PDF Reports
- ✅ Jeden Monat: `PDF-Report_[Monat]_[Jahr].pdf`
- ✅ Inhalt: Belege-Verzeichnis + Vollständigkeitsprüfung
- ✅ Format: Für Steuerberater lesbar/archivierbar
- ✅ Timeline: Alle Monate Jan-Mai bis 31. Mai 2024

---

## 📋 Skill-Spezifikationen

Siehe `.claude/skills/` für vollständige Dokumentation:
- `.claude/skills/beleg-check.md`
- `.claude/skills/konto-abgleich.md`
- `.claude/skills/google-drive-sorter.md`
- `.claude/skills/daten-audit.md`

---

## 🏗️ Architektur

```
Rechnungs-PDFs/Fotos (Google Drive)
        ↓
  /beleg-check
 (Erkennung)
        ↓
   LAOLA Einträge
  (strukturiert)
        ↓
   Bank-CSV
   (Kontoauszug)
        ↓
 /konto-abgleich
(Matching: bezahlt/offen)
        ↓
   LAOLA updated
   (mit Zahlungs-Status)
        ↓
/google-drive-sorter
 (Fotos archivieren)
        ↓
   Drive-Struktur
  /2024/01_Januar/...
        ↓
 /daten-audit
(Verifikation + PDF)
        ↓
   Fertig für
   Steuerberater!
```

---

## 📅 Timeline

| Phase | Zeitraum | Skill(s) | Deliverable |
|-------|----------|----------|-------------|
| Phase 1 | Apr 1-15 | `/beleg-check` | Skill live + 10 Testbelege |
| Phase 2 | Apr 15-30 | `/konto-abgleich` | Bankabgleich funktioniert |
| Phase 3 | Mai 1-15 | `/google-drive-sorter` | Drive strukturiert |
| Phase 4 | Mai 15-31 | `/daten-audit` | PDF-Reports Jan-Mai |
| Final | Ende Mai | Alle 4 | Übergabe an Steuerberater |

---

## 💰 Budget

- **Einmalig:** ~150-200€ (Skill-Entwicklung)
- **Laufend:** 20-30€/Monat (aus €100-Budget)
- **Tokens pro Skill:**
  - `/beleg-check`: ~10€/Monat
  - `/konto-abgleich`: ~8€/Monat
  - `/google-drive-sorter`: ~5€/Monat
  - `/daten-audit`: ~3€/Monat

---

## 🎓 Besonderheiten

✅ **Deutsch-optimiert** – für deutsche Steuern/GoBD
✅ **Pizza-Service-Fokussiert** – einfache, 1-Personen-Buchhaltung
✅ **Token-effizient** – läuft nur wenn nötig
✅ **Lexware-kompatibel** – passt zu deutschen Standards
✅ **Steuerberater-ready** – PDF-Reports direkt nutzbar

---

## 🚀 Nächster Schritt

```bash
1. Bestätigung: "Los geht's!" 
   ↓
2. Skill 1 (`/beleg-check`) live
   ↓
3. Teste mit 1-2 Rechnungen
   ↓
4. Feedback → Skill 2 starten
```

---

**Projekt-Lead:** Savas (sanlisavas82@gmail.com)
**Repository:** sanlisavas82-ctrl/freenlp
**Branch:** `claude/sharp-fermi-rny8mb`
**Status:** 🟢 Bereit zum Starten
