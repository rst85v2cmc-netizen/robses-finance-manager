PERSONAL FINANCE MANAGER – V1

Enthalten:
- Dashboard mit Nettovermögen, Konten, Forderungen, Verbindlichkeiten und Monatsbudget
- Konten manuell verwalten
- Forderungen/Schulden erfassen und als bezahlt markieren
- Einnahmen und Ausgaben protokollieren
- Monatliche Fixkosten mit Aktiv/Pausiert und Fälligkeitstag
- Netto-Monatsplanung: Nettogehalt + sonstige Netto-Einnahmen - aktive Fixkosten - ETF-Sparplan
- ETF-Wert, investierter Betrag, Performance und Sparplan
- JSON-Backup exportieren und importieren
- Lokale Speicherung im Browser (localStorage)

WICHTIG:
Die App speichert Daten nur im lokalen Browser-Speicher des Geräts. Keine Bankverbindung,
kein Server-Backend und keine automatische iCloud-Synchronisierung. Löschen von Website-Daten
kann die Daten entfernen. Bitte regelmäßig über den Backup-Bereich exportieren.

AUF DEM IPHONE INSTALLIEREN:
1. Die Dateien müssen auf einem HTTPS-Webserver bereitgestellt werden, damit die PWA-Installation
   und Offline-Funktion funktionieren. Ein lokaler Dateiaufruf (file://) reicht nicht.
2. Die HTTPS-Adresse in Safari auf dem iPhone öffnen.
3. Teilen -> Zum Home-Bildschirm.
4. App über das neue Symbol öffnen.

Die App nutzt localStorage und einen Service Worker. Die erste Online-Öffnung lädt die Dateien;
danach kann die Oberfläche offline funktionieren. Der lokale Speicher ist an Browser und Gerät
gebunden. Ein Backup kann manuell exportiert und später importiert werden.

Hinweis zur Finanzlogik:
- Kontostände werden manuell gepflegt.
- Buchungen werden protokolliert, ändern Kontostände aber nicht automatisch, um Doppelzählung
  zu vermeiden.
- ETF-Depotwert wird als Vermögenswert behandelt, sofern du den entsprechenden Kontostand
  im Depotkonto pflegst.
- Die Monatsplanung berücksichtigt keine variablen Ausgaben, wie gewünscht.
