# Fussball-Tabellen

Hier entsteht eine Fussball Tabellen Auswahl für Verschiedene Ligen und Meisterschaften.
Es wird über ESPN abgerufen und ist immer aktuell.

### Die Folgenden Tabellen habe ich hinzugefügt
   Englische Ligen 1-4 (Premier League, Championship, League One, League Two)
   
   Bundesliga 1&2
   
   Spanische Liga 1&2
   
   Französische Liga 1&2

   Serie A

   Champions League

   Europa League

   Europameisterschaft Gruppe A-F


# Installation

Alle Tabellen stecken in einer Package-Datei: `packages/fussball_tabellen.yaml`.
Jeder Wettbewerb wird nur einmal abgefragt, alle 15 Minuten.

1. Falls noch nicht vorhanden, in der `configuration.yaml` Packages aktivieren:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

2. Den Ordner `packages` in euer `config`-Verzeichnis anlegen und `fussball_tabellen.yaml` hineinkopieren.
   Ligen, die ihr nicht braucht, einfach löschen.
3. Unter Entwicklerwerkzeuge die Konfiguration prüfen und Home Assistant neu starten.

Die Sensoren heißen dann z. B. `sensor.bundesliga_tabelle`, `sensor.premier_league_tabelle` oder `sensor.uefa_champions_league`.

## Tabellen-Karte

Für die Tabelle braucht ihr die flex-table-card, die ihr über HACS installieren könnt.
Wie man HACS installiert, findet ihr im Link.

Link zum Thomas von "Steuer dein Leben" um HACS zu installieren: https://youtu.be/s9LAMHqfTxs

Link zur flex-table-card: https://github.com/custom-cards/flex-table-card

Fertige Karten liegen im Ordner `karten`. Karte hinzufügen, "Manuell" wählen, den Code hineinkopieren
und bei `include:` den gewünschten Sensor eintragen.

Hinweis: Der Tabellenplatz wird über seinen Namen (`rank`) gelesen und nicht mehr über eine feste Position.
ESPN hat die Reihenfolge der Werte geändert, dadurch stand vorher überall Platz 0.


# Schlusswort

Ihr könnt gerne Verbesserungsvorschläge machen oder selber anpassen.
Viel Spaß mit den Tabellen und wenn es Fragen gibt, könnt Ihr mir gerne schreiben.
