# Dynasty league analyzer

Open the page, type a Sleeper league ID and press Analyze. It loads the league live from Sleeper's
public API (no login), including up to six past seasons of history, and shows:

- **Rankings**: every team by overall dynasty value, win-now strength and future value, plus a chart.
- **Team report / Moves / Roster**: strengths, weaknesses, position grades, trade targets with
  offers, sell candidates, waiver pickups and the full roster. Pick your own team to highlight it.
- **Pick values / Rookie draft**: draft-pick values re-cut for the league's size and format, and a
  projected rookie draft.
- **History**: records by season, manager grades, trade winners and losers, drafting and waiver hits.

Values come from a dynasty model built on nflverse stats and FantasyPros consensus, re-scored for each
league's scoring and starting lineup. It is a single self-contained file (`index.html`), so it also
works when downloaded and opened in a desktop or Android browser.

## Updating

The player and pick values are baked into `index.html`. To refresh them, rebuild the page from the
model project (`python dynasty_update.py`, then `python build_league_page.py --demo <league_id>`)
and replace `index.html` here with `output/league/site/index.html`. GitHub Pages republishes within a
minute or two of the push.
