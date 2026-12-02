# Handoff: NBA 9-Cat dashboard for the YTBBB league

Written Dec 2, 2026 (fantasy week 7). Read this first; `README.md` has the longer user-facing description.

## 1. What the dashboard does

A static website (plain HTML + JavaScript, no build step) hosted on GitHub Pages. It reads the `data/*.js` files that a GitHub Action refreshes every hour from ESPN.

| Page | What it is for |
|---|---|
| `index.html` (home) | **League view.** Every matchup this week as an ESPN-style box score, an all-teams category table colored by league rank, and where our team ranks. The current week's score also updates live from the browser while the page is open. |
| `players.html` | **Player tool.** Ranks every player by z-score in the 9 categories, with punt toggles, a My Team report, free-agent suggestions and a matchup preview against any team. |
| `trades.html` | **Trade Finder.** Searches every 1-for-1 and 2-for-2 trade with every team, ranks them by extra categories won per week, and keeps only trades that are fair to the other manager. Players can be locked and categories punted. |

Live site: **https://nnn-2912.github.io/NBA-STATS/** (the repository was renamed from `desktop-tutorial`; the old `/desktop-tutorial/` address 404s). The git remote still says `desktop-tutorial` and redirects.

The Claude artifact preview (`claude.ai/artifact/TVKSfkcXd5xsYMvkFPt4B3`) is an old snapshot and is not updated. Don't use it.

## 2. How it is updated

**Automatically.** `.github/workflows/update-data.yml` runs **every hour** (cron `17 * * * *`) on the default branch (`main`). It runs three scripts, then commits any changed data files:

| Script | Writes | Notes |
|---|---|---|
| `scripts/fetch-espn.mjs 2027` | `data/players.js` | Projections, season stats and last season for ~475 players. Falls back to `data/seed-players.js` if missing. |
| `scripts/fetch-schedule.mjs 2027` | `data/schedule.js` | NBA game dates per team. Used for who plays on which day. |
| `scripts/fetch-league.mjs` | `data/league.js`, `data/my-team.js`, `data/matchup.js`, `data/standings.js` (and `data/settings.js` on the work branch) | All 13 rosters, our lineup slots, this week's score, standings and every week's box scores. |

The data files are generated. **Don't edit them by hand** (they are overwritten). The one exception: the `note` fields in `data/my-team.js` are kept for players who stay on the roster.

**Manually.** GitHub → Actions → "Update player data" → Run workflow. Pushing a change to any of the scripts or the workflow also triggers a run on that branch.

**Common changes**
- **League or team ID:** edit `LEAGUE_ID` and `MY_TEAM_ID` in the workflow (currently `1306956773` and `24`).
- **Categories:** the category list is defined separately in `index.html`, `players.html` and `trades.html` (search for `const CATS`). Change all three.
- **Private league:** add `ESPN_S2` and `SWID` as repository secrets. The workflow already passes them in. The league is public today, so no secrets are set.
- **Preview locally:** `python3 -m http.server 8765` in the repo root, then open `http://localhost:8765/`.

## 3. League settings and key categories

- **ESPN league 1306956773**, 13 teams, head-to-head categories, public (no login needed to read).
- **Our team:** team #24, currently named **Excel Sports Management** (earlier **Ball in the Family**). Team names change often; the dashboard always uses ESPN's current names.
- **9 categories:** FG%, FT%, 3P%, REB, AST, A/TO, STL, BLK, PTS. A week is won by taking more categories than the opponent (5 of 9 wins).
- **Roster:** 13 players = 10 active slots (PG, SG, SF, PF, C, G, F, 3 UTIL) + 2 bench + 1 IR.
- **Weekly games limit:** **35** in weeks 4 and 7 (both 7-day weeks). Week 3 was **30**; the reason is unknown. It is a ceiling, not a target. ESPN's settings contain one games-played limit of `5` on an unnamed slot, which fits "5 per day × 7 days" but isn't confirmed. Matchup weeks run Monday–Sunday (US dates).
- **Where we stand (average finished week, 13 teams):** FG% 3rd · FT% 13th · 3P% 2nd · REB 2nd · AST 2nd · A/TO 2nd · STL 2nd · BLK 3rd · PTS 12th. The **gaps are FT% and PTS**; everything else is a strength.
- **Record:** 5–1 after six weeks, 1st seed.
- **Core players to keep:** Alperen Şengün, Karl-Anthony Towns, Dyson Daniels.

## 4. This week's matchup state (week 7, Nov 30 – Dec 6)

Opponent: **WentToAPSpent200K** (manager: Paolo). Score at the Dec 2 23:21 UTC sync: **7–2 to us**.

| Category | Us | Them | |
|---|---|---|---|
| FG% | .488 | .467 | W |
| FT% | .605 | .706 | L |
| 3P% | .348 | .345 | W (close) |
| REB | 77 | 57 | W |
| AST | 68 | 38 | W |
| A/TO | 3.78 | 1.81 | W |
| STL | 11 | 6 | W |
| BLK | 9 | 3 | W |
| PTS | 165 | 169 | L (close) |

- **Games:** 12/35 used through Dec 1. Plan: start every player who has a game (about 18 more, finishing near 30/35), because every extra game helps and the cap isn't binding.
- **Win chance:** about **98%** by simulation. FT% is almost certainly lost and PTS is a coin flip, but we only need 5 categories.
- **Remaining games for us (US dates):** Dec 2: Towns, Bane, Gobert, McDaniels, Hyland, Daniels, Wells · Dec 3: Giddey, Sarr · Dec 4: Daniels · Dec 5: Wells · Dec 6: Towns, Bane, Gobert, McDaniels, Hyland, Şengün, Sarr. DeRozan (IR slot, games Dec 2 and Dec 6) is optional and barely changes the odds.
- **Roster notes:** VanVleet is OUT and Podziemski is day-to-day (no games this week). Check ESPN that Giddey and Sarr are in active slots on their game days.
- **Paolo:** Anthony Edwards (IR) and Stephon Castle are OUT. His active players on Dec 2 were Sabonis, Nembhard, Dosunmu, Green, Queen, McCain and da Silva. He has about 19 games left, all healthy players are being used, and he won't reach the cap. His main risk to us is Edwards or Castle returning.

## 5. On the work branch but not on the main site

Branch: **`claude/nba-fantasy-stats-checker-5idrqz`** (develop here; don't push elsewhere without permission). It equals `main` plus:

1. **League settings capture** (`scripts/fetch-league.mjs` + one line in the workflow): writes `data/settings.js` with any limit-related settings ESPN returns, lineup slots and matchup periods.
2. **Opponent lineup capture** (`scripts/fetch-league.mjs`): adds `opponentLineup` (name + Starter/Bench/IR slot) to `data/matchup.js`. Nothing on the site displays it yet.
3. This `HANDOFF.md`.

The hourly cron only runs on `main`, so on the branch these files refresh only when a script is pushed. **No pull request has been opened**; open one in the GitHub UI (branch → Compare & pull request) to ship these.

History note: the branch was reset to `main` on Dec 2 (force-with-lease) because the pre-rename copy had unrelated history. The old tip was `c912ae99f9f4c4b3d45d8f7f01811368f8e5400b`.

## 6. Open to-dos

**Ship it**
- [ ] Open and merge a PR for section 5 so the main site gets the settings and opponent-lineup data.
- [ ] `README.md` says data refreshes "every 3 hours" and still names the old team; the workflow is hourly. Update it.

**Product ideas not built**
- [ ] Show the opponent's lineup on the dashboard (the data is already saved in `matchup.js` on the branch).
- [ ] Save the full-season fantasy schedule (who we play each future week). An earlier version of this was lost in the rename and is not in the scripts now.
- [ ] Work out the weekly games-limit rule (30 vs 35). ESPN doesn't state it; ask the user for each week's number, or look further in `data/settings.js`.
- [ ] The "Bye" label on the home page can briefly list the wrong teams right after a team rename. It fixes itself on the next sync.

**League decisions pending (status unknown, check ESPN)**
- Robert (Aura Ballers) offered Booker + Bey for Daniels + VanVleet. Judged bad (about −0.7 categories a week). Counter ideas: Booker + Bey for VanVleet + Gobert, or Avdija + Jabari Smith Jr. for Giddey + Gobert.
- Cedric (Black Hammer) offered Tatum + Wendell Carter Jr. for Daniels + Towns. Judged bad (about −0.8). Counter idea: Tatum + Mo Bamba for Bane + Gobert.
- Other targets studied: Austin Reaves (fixes FT% and PTS; best fit), Tatum + Kessler, Giannis (only if we deliberately give up FT%). Wembanyama and Jamal Murray were ruled out by their managers.
- Biggest team-building lever: Gobert shoots about 43% from the line and is the main cause of the FT% gap.

## 7. Gotchas

- **The sandbox can't reach ESPN or `github.io`**, so all ESPN data comes through the GitHub Action. A stale `matchup.js` just means the hourly run hasn't happened yet; the page's live feed covers the current week while it is open.
- **Team names change** (one manager has used four different names so far). Match teams by their roster, not by name, in any new analysis.
- **The GitHub MCP tools are retired** for this organization, and `gh` may not be logged in. If a session can't open a PR, use the GitHub UI.
- **Analysis conventions used so far:** blended stats (this season weighted by games / (games + 10) against ESPN's projection), z-scores against a 169-player pool (13 teams × 13), a team's strength = its best 10 healthy players, and "categories won per week" from a normal model with σ = 2.5.
