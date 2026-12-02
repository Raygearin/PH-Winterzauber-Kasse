# PH Winterzauber – Kasse

Eine schlanke, browserbasierte Kassen-App für den PH-Winterzauber.

## Start

Die App besteht aus `index.html` und benötigt keinen Build-Schritt. Öffne `index.html` im Browser oder aktiviere GitHub Pages unter **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save**.

## Funktionen

- Artikel antippen und Warenkorb verwalten
- Preise und Kategorien bearbeiten
- Pfand als eigener Artikel
- Gesamtsumme und Rückgeldanzeige
- Tagesumsatz und Artikelübersicht
- CSV-Export sowie JSON-Sicherung/Wiederherstellung

## Hinweis zu Daten und Betrieb

Verkaufsdaten werden mit `localStorage` nur im Browser des jeweiligen Geräts gespeichert. Es gibt keine automatische Synchronisierung zwischen Geräten und keinen zentralen Datenbestand. Vor Browserwechsel oder Löschen von Website-Daten eine JSON-Sicherung exportieren. Die App ist offline nutzbar, sobald sie einmal geladen wurde; ein erster Abruf der GitHub-Pages-Adresse braucht Internet.

**Vor dem ersten Verkauf:** Preise unter „Einstellungen“ eintragen. Artikel mit Preis 0 sind absichtlich nicht kassierbar.
