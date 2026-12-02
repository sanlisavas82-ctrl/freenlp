# Skill: /google-drive-sorter
Automatische Fotoarchiv-Organisation für LAOLA Buchhaltung Monat für Monat

## Was macht dieser Skill?

Organisiert Rechnungs-Fotos im Google Drive und verlinkt sie mit LAOLA-Einträgen:
- Erstellt Ordnerstruktur: `/2024/01_Januar/Rechnungen_Lieferand/`
- Verlinkt Fotos mit entsprechenden LAOLA-Rechnungs-Einträgen
- Benennt Dateien nach einheitlichem Schema
- Optional: OCR-Text extrahieren

## Aufruf

```
/google-drive-sorter [Google-Drive-Folder-URL] [Jahr] [Monat]
```

## Beispiel

```
/google-drive-sorter https://drive.google.com/drive/folders/XXXX 2024 April
```

## Rückgabe (JSON)

```json
{
  "ordnerstruktur_erstellt": true,
  "basis_pfad": "/2024/04_April/Rechnungen",
  "dateien_organisiert": 23,
  "verlinkt_mit_laola": 23,
  "umbenennung": [
    {
      "alt": "IMG_2024_04_15_001.jpg",
      "neu": "2024-04-15_Lieferando_125,50EUR.jpg"
    }
  ],
  "status": "complete",
  "hinweise": "Alle Fotos archiviert und mit LAOLA-Einträgen verlinkt"
}
```

## Ordner-Struktur

```
Google Drive/
└── 2024/
    ├── 01_Januar/
    │   └── Rechnungen_Lieferand/
    │       ├── 2024-01-10_Lieferando_89.99EUR.pdf
    │       ├── 2024-01-15_Amazon_125.50EUR.pdf
    │       └── ...
    ├── 02_Februar/
    └── ...
```

## Integration mit LAOLA

- ✅ Fotos automatisch in LAOLA verlinkt
- ✅ Einheitliche Namensgebung: `YYYY-MM-DD_Lieferant_Betrag.jpg`
- ✅ Keine Duplikate (Prüfung auf vorhandene Dateien)
- ✅ OCR-Optional für Volltextsuche

## Token-Kosten

~5€/Monat bei durchschnittlicher Nutzung

---

**Status:** Skill 3 von 4 | **Priorität:** Mittel | **Deadline:** Ende Mai
