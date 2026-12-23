# Football Tables

Football league tables for Home Assistant, covering several leagues and tournaments.
The data comes from ESPN and is always up to date.

### Included tables

- Germany: Bundesliga, 2. Bundesliga
- England: Premier League, Championship, League One, League Two
- Spain: LaLiga, LaLiga 2
- France: Ligue 1, Ligue 2
- Italy: Serie A
- Champions League
- Europa League
- European Championship, groups A–F

# Installation

All tables live in a single package file: `packages/fussball_tabellen.yaml`.
Each competition is fetched only once, every 15 minutes.

1. If you haven't already, enable packages in your `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

2. Create a `packages` folder in your `config` directory and copy `fussball_tabellen.yaml` into it.
   Simply delete any leagues you don't need.
3. Check the configuration under Developer tools and restart Home Assistant.

The sensors are then called, for example, `sensor.bundesliga_tabelle`, `sensor.premier_league_tabelle` or `sensor.uefa_champions_league`.

## Table card

The tables are displayed with the [flex-table-card](https://github.com/custom-cards/flex-table-card), which you can install through HACS.

Ready-made cards are in the `karten` folder. Add a card, choose "Manual", paste the code
and set the sensor you want under `include:`.

Note: the position column reads the value by its name (`rank`) instead of a fixed index.
ESPN changed the order of the values, which made every table show position 0.

# Final words

Suggestions for improvement are welcome, and feel free to adapt everything to your needs.
Have fun with the tables, and if you have any questions, just get in touch.
