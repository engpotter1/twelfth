# TWELFTH

**Playing at home is worth 0.30 goals a game in the Premier League. Probably less than it was.**

TWELFTH measures home advantage across fifteen complete seasons (2011/12 to 2025/26) - 5,700 matches, 39 clubs - and asks two questions about it: how big is it, and is it shrinking?

Everything on the page is computed in the browser from match data embedded in the file. No server, no API keys, no network at runtime. Change a season in the table and the model refits.

## The finding

- **Home advantage is real and it is large.** Home sides score 1.24 goals for every away goal (95% interval 1.20 to 1.28), and win 45% of matches.
- **It is probably shrinking, but only just.** A precision-weighted regression across the fifteen seasons gives a slope of -0.91% a season, a standard error of 0.46%, and t = -1.97. That is 8.7% per decade. The interval excludes zero by a hair, so the page says "probably" rather than "is".
- **One season argues for the mechanism, not just the trend.** In 2020/21 the home effect fell to 1.01 with a 95% interval of [0.89, 1.14] - which includes no home advantage at all - and home teams took fewer points a game than away teams (1.36 against 1.43), the only season in the set where that happened. That was the season played behind closed doors. The page derives the weakest season at runtime rather than hard-coding it, and frames it as the closest thing this dataset has to a controlled test of what a crowd is worth.
- **It is worth about 7 points a season.** 0.39 more points a game at home, over 38 games with 19 at home, is roughly 7.44 points a year - the difference between mid table and a European place.

## Does it predict anything?

A fitted Poisson goals model is checked against what actually happened, and against a naive base rate that always names the most likely outcome:

| | Model | Base rate |
|---|---|---|
| Log loss | 0.933 | 1.066 |
| Brier score | 0.552 | 0.645 |
| Accuracy (most likely outcome) | 56.0% | 44.6% |

The gains are real but modest, and they come from knowing which matches are likely to be close rather than from calling draws: the model almost never names a draw as the most likely result, and draws are about a quarter of all matches. The page states this plainly rather than presenting 56% as a triumph.

## How it is built

- **Data.** One CSV per season from [football-data.co.uk](https://www.football-data.co.uk/englandm.php), reduced to date, home team, away team, goals for and against. 5,700 rows, embedded as a compact array inside the page. The current partial season is excluded, because a partial season would drag the trend around.
- **Model.** Per season and pooled: a Poisson goals model with a home effect, fitted in the browser. The home effect is reported as a ratio with a 95% interval, not a bare number.
- **Trend.** A regression across the fifteen seasonal estimates, weighted by each season's precision, so a noisy season pulls less than a tight one.
- **Skill.** Calibration bands (predicted home-win probability against observed frequency) and proper scoring rules (log loss, Brier) against the base rate, computed on the embedded matches.
- **Front end.** One self-contained `index.html` with a canvas hero, hand-drawn SVG charts and no dependencies. No build step, no bundler, no framework.

## Honest limits

The model knows nothing about who is on the pitch. Injuries, transfers, fixtures, crowd size and weather are all invisible to it, and it treats every club's home effect as the same within a season. It assumes goals arrive independently, which is close but not exact. It assumes the fifteen seasons are comparable when stadiums, pitches and refereeing have all changed. It is a careful measurement of one effect, not a match predictor.

## Running it

Open `index.html`. That is the whole thing.

## Data credit

Match results: [football-data.co.uk](https://www.football-data.co.uk/englandm.php), English league archive.
