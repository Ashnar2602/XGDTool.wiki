# Benutzerhandbuch & Technische Dokumentation — XGDTool (v1.4.0)

<p align="center">
  <a href="User-Manual-English">English</a> · 
  <a href="Guida-Uso-Italiano">Italiano</a> · 
  <a href="User-Manual-Spanish">Español</a> · 
  <a href="User-Manual-French">Français</a> · 
  <b>Deutsch</b> · 
  <a href="User-Manual-Portuguese">Português</a> · 
  <a href="User-Manual-Chinese">简体中文</a>
</p>

---

## 1. Uebersicht

**XGDTool** (High-Performance Fork von **Ashnar2602**, basierend auf dem Originalwerk von **WiredOpposite**) ist ein vielseitiges Konvertierungs-, Pruef- und Optimierungswerkzeug fuer **Original Xbox** und **Xbox 360** Disc-Images.

Drei Ausfuehrungen stehen bereit:
* **XGDTool-GUI (Windows)**: Desktop-Oberflaeche mit Dark Mode, Drag & Drop-Warteschlange, Image-Verifizierung und Kontextmenue-Integration.
* **XGDTool-CLI (Windows)**: Standalone-Kommandozeilenprogramm fuer Skripte und Stapelverarbeitung ohne externe Abhaengigkeiten.
* **XGDTool-Android (Android 8.0+)**: Native App mit Material 3 Dark Theme, Zero-Copy-Speicherzugriff und 7 Sprachen.

---

## 2. Windows Grafische Benutzeroberflaeche (XGDTool-GUI)

### 2.1 Warteschlangenverwaltung per Drag & Drop
1. Starten Sie `XGDTool-GUI.exe`.
2. Ziehen Sie `.iso`-, `.xiso`-, `.cso`-, `.cci`-, `.zar`-Dateien oder Spielordner in das Fenster.
3. Alternativ koennen Sie ueber die Schaltflaechen Dateien oder Ordner hinzufuegen.
4. Die Warteschlange zeigt Pfad, Groesse und aktuellen Status an.

### 2.2 Ausgabeformate
* **XISO**: Bereinigtes Image fuer optische Medien oder Emulatoren.
* **GoD (Games on Demand)**: Xbox 360 Paketformat (`00007000`) fuer RGH/JTAG-Konsolen.
* **ZAR (ZArchive)**: Paralleles Zstandard-Kompressionsarchiv, optimiert fuer Xenia Canary.
* **CSO**: LZ4-blockkomprimiertes Disc-Image.
* **CCI**: LZ4-chunkkomprimiertes Image fuer Original Xbox Emulatoren.
* **Ordner Extrahieren**: Direktes Entpacken des ISO-Dateisystems in einzelne Dateien.

### 2.3 Image-Verifizierung (Verify Image)
* Klicken Sie auf **Verify Image**, um eine nicht-destruktive Pruefung des Disc-Images durchzufuehren.
* Ueberprueft Disc-Geometrie (XGD2/XGD3), AVL-Dateisystem, Title ID, Spieltitel und berechnet CRC32, MD5 sowie SHA-1.

### 2.4 Optionen & Einstellungen
* **Intelligente Umbenennung (`[<TitleID>] <GameName>`)**: Benennt die Ausgabedatei automatisch nach dem offiziellen Schema.
* **.dvd-Datei Erzeugen**: Erstellt eine passende `.dvd`-Datei mit korrektem Layerbreak fuer ImgBurn.
* **Vollstaendiges Scrubbing**: Bereinigt ungenutzte Sektoren direkt im Arbeitsspeicher.
* **Windows Explorer Kontextmenue**: Integriert XGDTool ueber die Schaltflaeche direkt in das Rechtsklick-Menue.

---

## 3. Kommandozeile (XGDTool-CLI)

### 3.1 Syntax
```powershell
XGDTool-CLI.exe [OPTIONEN] <Eingabepfad> [Ausgabepfad]
```

### 3.2 Optionen-Tabelle

| Option | Argument | Beschreibung |
| :--- | :--- | :--- |
| `--xiso` | Keine | Konvertiert nach ISO / XISO |
| `--god` | Keine | Konvertiert in Games on Demand (GoD) |
| `--zar` | Keine | Erstellt ein ZArchive (Zstandard)-Archiv |
| `--cso` | Keine | Erstellt ein CSO (LZ4)-Image |
| `--cci` | Keine | Erstellt ein CCI (LZ4)-Image |
| `--extract` | Keine | Extrahiert Dateisystem in Ordner |
| `--verify` | Keine | Prueft Disc-Integritaet und Header |
| `--smart-rename` | Keine | Benennt Ausgabe als `[<TitleID>] <GameName>` um |
| `--threads` | `<N>` | Anzahl der Threads fuer parallele Kompression |
| `--level` | `<1-6>` | Zstd-Kompressionsstufe fuer ZAR (Standard: 2) |
| `--dvd` | Keine | Erstellt `.dvd`-Datei mit Layerbreak |
| `--full-scrub` | Keine | Nullt ungenutzte Padding-Sektoren |
| `--checksum` | Keine | Berechnet CRC32, MD5 und SHA-1 |
| `--register-shell` | Keine | Registriert Rechtsklick-Kontextmenue im Explorer |
| `--unregister-shell` | Keine | Entfernt das Kontextmenue aus dem Explorer |
| `-h`, `--help` | Keine | Zeigt Hilfe an und beendet |

---

## 4. Android-Anwendung (XGDTool-Android)

* **Zero-Copy Speicher-Engine**: Direkter POSIX-Dateizugriff auf internen Speicher und MicroSD-Karten ohne Cache-Kopien.
* **Hardware-Beschleunigtes CRC32**: Bis zu 15–20 GB/s auf modernen ARM64-Geraeten.
* **Hintergrunddienst**: Stabile Konvertierung auch bei gesperrtem Bildschirm.
