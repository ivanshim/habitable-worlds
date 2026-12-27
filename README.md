# Habitable Worlds

A repeatable search of NASA's Exoplanet Archive for small planets in the habitable zone.

**Read the write-up:** https://www.ivanshim.com/habitable-worlds/

As of 27 December 2026, 22 of 6,488 confirmed planets are small, probably rocky, and in the conservative habitable zone. None is confirmed to be habitable.

![Starlight received against star temperature for the 22 candidates](habitable-zone.png)

## Run it

```
pip install pandas numpy matplotlib
python find_habitable_worlds.py --offline
python plot_charts.py
```

Leave out `--offline` to download the latest archive data. This overwrites the snapshot and results. The text and table in `index.md` are written by hand and don't update themselves.

## Files

- `find_habitable_worlds.py`: downloads the archive table and applies the filters
- `plot_charts.py`: draws both charts
- `habitable_worlds.csv`: the 39 optimistic-zone planets, including three flagged as controversial
- `nasa_pscomppars_snapshot.csv`: the archive table as downloaded on 27 December 2026
- `index.md`: the write-up

## Credits

Data: [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/). Produced with Claude (Anthropic). The programs are under the MIT License, which doesn't cover the archive's data.
