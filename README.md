# Fantasy Model site

One GitHub Pages site with four linked pages (the bar at the top of every page switches between them):

| Page | File | What it is |
|---|---|---|
| League analyzer | `index.html` | Type a Sleeper league ID and press Analyze. |
| Weekly projections | `weekly.html` | This week's PPR projections for QB/RB/WR/TE with matchup, weather and injury notes. |
| Dynasty rankings | `dynasty.html` | Dynasty values from the model. |
| 2027 prospects | `prospects.html` | The 2027 rookie class with NFL comps and rookie pick values. |

## League analyzer

It loads the league live from Sleeper's public API (no login), including up to six past seasons, and shows:

- **Rankings**: every team by overall dynasty value, win-now strength and future value, plus a chart.
- **Team report / Moves / Roster**: strengths, weaknesses, clickable position grades, trade targets with
  offers (open any of them in the trade calculator), sell candidates, waiver pickups and the full roster
  with this season's actual PPG.
- **Lineup**: the best lineup for this week from the weekly projections, filling the league's own slots
  (flex and superflex included), compared with the lineup currently set in Sleeper, with start/sit calls
  and reasons (injury, matchup, team total, weather). Players whose game already kicked off show their actual points from Sleeper (league scoring) and are locked in place. Kickers and defenses use Sleeper's weekly projections in the league's scoring.
- **Trade calculator**, **Rookie draft**, **History** (trades judged over each player's time on the
  team, pickups, GM grades) and **Drafts** (grades for each past draft).

Every page is a single self-contained HTML file, so it also works when downloaded.

## The weekly projections are a snapshot

Scheduled runs are turned off, so the weekly page and the Lineup tab show the week and "as of" time they
were built. They do not update on their own. Re-run before lineups lock to pick up late injury and
weather news.

## Updating and pushing

From the model project (`fantasy_model/`):

```bash
python run_week.py --season 2026 --week 15        # weekly projections -> output/site/index.html, output/latest.json
python dynasty_update.py                           # dynasty values (optional, slower)
python build_league_page.py --demo <league_id>     # analyzer; embeds the latest weekly projections for the Lineup tab
python publish_site.py --repo ~/league-analyzer    # copies the 4 pages here, links them, adds the nav bar
cd ~/league-analyzer && git add -A && git commit -m "Update week 15" && git push
```

`publish_site.py` copies HTML only (no code, data files or keys). GitHub Pages republishes within a
minute or two of the push; if the old page still shows, do a hard refresh.
