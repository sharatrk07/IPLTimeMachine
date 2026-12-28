# T20 Time Machine: project plan

Exported 28 December 2026. Online copy: https://claude.ai/artifact/6pDu8prw4cV6XV76ritZ1G

## What we are building

A responsive web app that lets fans explore IPL history through charts, player and team pages, comparisons, a data-only chatbot and live scores. A 3D player in the team’s colours appears beside the stats. It is also a resume project, built at 15–20 hours a week.

| Decision | Choice |
| --- | --- |
| Frontend | React 19.3 with TypeScript (replaces Angular) |
| Backend | Java 25 and Spring Boot 4.2 |
| Database | PostgreSQL on Neon |
| Team names | Plain text; renamed teams count as one team |
| Jerseys | Our own design in team colours; no logos, sponsors or real faces |
| 3D player | Reused from [PowerPlay](https://github.com/sharatrk07/PowerPlay), one body for every player |
| Player card | A popup: 3D player on the left, stats on the right; stacked on phones |
| Auction prices | 2018 onwards, year by year |
| Live scores | CricketData free API, a few minutes late, with a “last updated” time |
| Login | Google sign-in, last step of Version 1; saves favourite team, jersey and comparisons |

## Version 1 features

A feature counts as finished only when its “done” test passes on the live site. Mobile layout and dark/light theme apply to every screen from the start.

| # | Feature | Done when |
| --- | --- | --- |
| 1 | Data import | All Cricsheet IPL matches load; running it twice adds no duplicates; a gap report lists missing values |
| 2 | History timeline and season pages | Every season shows champion, matches and top performers; 3 seasons match published records |
| 3 | Home dashboard | Key numbers, team wins, run and wicket leaders, player growth, strike rate and economy trends, toss impact and venue scoring all filter by season |
| 4 | Player and team pages | Any player is found by name; career totals match published figures for 10 sample players |
| 5 | Batter vs bowler matchups | Shows balls, runs, dismissals and strike rate for any pair |
| 6 | Phase analysis | Powerplay, middle and death overs shown for players and teams |
| 7 | Rivalry Arena | Two players or two teams compared side by side with graphs |
| 8 | Shareable links | Opening a shared link restores the same comparison |
| 9 | Auction prices | Price by season from 2018, with the source credited; missing values show as “not available” |
| 10 | 3D player popup | Jersey colour and name change with team and season; works on a phone; a flat image appears if 3D fails |
| 11 | Chatbot | 30 test questions answered correctly; says it doesn’t know when the data is missing |
| 12 | Live scores | Shows score and “last updated”; stays within the daily request limit |
| 13 | Login | Google sign-in works, and favourites are still there on another device |

Stretch goals: “On this day in IPL” and plain-language tips for each statistic.

## Data and cleanup

You don’t need to collect match data by hand: Cricsheet provides it ball by ball, and our import job loads it.

| Data | Source | Note |
| --- | --- | --- |
| Matches and balls | [Cricsheet](https://cricsheet.org/downloads/), 1,243 IPL matches | [Open Data Commons Attribution licence](https://cricsheet.org/licensing/); credit it on the site |
| Auction prices, 2018–2027 | [iplt20players.com](https://iplt20players.com/data) | CC BY 4.0; price origin not stated, so spot-check |
| Player full names | IDs in the files above | Cricsheet uses short names; fix gaps by hand |
| Team names and colours | A small file we write | One row for each name a team has used |
| Live scores | CricketData API | Kept separate from historical stats |

Cleanup rules:

- Delhi Daredevils, Delhi Capitals and DC are one team. Do the same for other renames, such as Kings XI Punjab and Punjab Kings.
- Deccan Chargers and Sunrisers Hyderabad stay separate teams.
- Season labels such as 2007/08 display as one year, 2008.
- Different spellings of a venue map to one venue.

Stat rules (so numbers match published scorecards):

- Strike rate = runs × 100 ÷ balls faced; wides are not balls faced.
- Economy = runs charged to the bowler per 6 legal balls; byes and leg byes are not charged.
- Run outs don’t count as bowler wickets.
- Super overs are left out of career totals.

## Architecture

The React app calls only the Spring Boot API. The API reads Neon PostgreSQL and calls Gemini and CricketData. A separate import job loads Cricsheet and CSV files into the database.

*Diagram: The browser talks only to our backend (architecture · browser, backend, database, outside services)*

React app · pages, charts, 3D player\
Spring Boot API · stats, chat, live cache\
Neon PostgreSQL · matches, balls, prices\
Import job · Cricsheet and CSV files\
Gemini API · words the answers\
CricketData API · live scores

API keys stay on the backend. The import job runs on your laptop or on demand, not on the web server.

```
ipl-time-machine/
  frontend/            React + TypeScript (Vite)
    src/features/      dashboard, timeline, players, teams, rivalry, chat, live, auth
    src/components/    charts, cards, popup
    src/player3d/      reused from PowerPlay
    public/players/    3D model files
  backend/             Spring Boot
    src/main/java/.../ match, player, team, stats, rivalry, chat, live, auth
    src/main/resources/db/migration/
  importer/            Java import job
  data/                aliases and colours (downloads are not committed)
  docs/
```

## Database tables and API

One row per ball is the core; every statistic is calculated from it.

| Table | Holds |
| --- | --- |
| `franchise`, `franchise_name` | One row per team, plus each name it has used and its colours |
| `season` | Year, champion |
| `venue`, `venue_alias` | Grounds and their spellings |
| `player` | Cricsheet ID, short and full name, other site IDs |
| `match`, `match_player` | Result, toss, venue, stage; who played for whom |
| `innings`, `delivery` | Each innings and each ball: batter, bowler, runs, extras, wicket |
| `auction_price` | Player, season, team, price, source |
| `batting_season`, `bowling_season`, `matchup` | Pre-calculated summaries for fast pages |
| `live_cache` | Latest live response and fetch time |
| `app_user`, `favourite`, `saved_comparison` | Login features |

All endpoints start with `/api`. Only the account ones need login.

| Endpoint | Returns |
| --- | --- |
| `GET /seasons`, `/seasons/{year}` | Timeline and season page |
| `GET /dashboard?season=` | Key numbers and chart data |
| `GET /players?search=`, `/players/{id}` | Search and player stats |
| `GET /players/{id}/card?season=` | Popup stats and jersey colours |
| `GET /players/{id}/auction` | Price history |
| `GET /teams`, `/teams/{id}` | Team stats |
| `GET /matchups?batter=&bowler=` | Batter vs bowler |
| `GET /compare/players?a=&b=`, `/compare/teams?a=&b=` | Rivalry Arena |
| `POST /chat` | Answer from our data |
| `GET /live` | Cached live score and update time |
| `POST /auth/register`, `/auth/login`; `GET`, `PUT /me/favourites` | Account |

**Chatbot rule:** Gemini chooses from a fixed set of queries we write (player stats, matchup, season, team record) and words the result. It never writes its own database queries.

## Screens

There are eight screens and one popup. On phones, side-by-side panels stack.

Home dashboard:

```
+------------------------------------------------------+
| IPL Time Machine   Timeline Players Teams Rivalry  ◐ |
+------------------------------------------------------+
| [Live: score, last updated]           [Season: All v]|
| [Matches] [Runs] [Sixes] [Wickets]                   |
| [Team wins by season ]  [Toss impact               ] |
| [Run leaders         ]  [Wicket leaders            ] |
| [Strike rate trend   ]  [Venue scoring             ] |
+------------------------------------------------ [Ask]+
```

Player popup:

```
+-------------------------------------------+
| Player name                           [x] |
| +-------------+  Season [v]  Team [v]     |
| |  3D player  |  Matches  Runs  SR        |
| |  in jersey  |  Wickets  Economy         |
| |             |  Auction price            |
| +-------------+  [Full profile] [Compare] |
+-------------------------------------------+
```

Rivalry Arena:

```
+---------------------------------------------+
| [Players | Teams]              [Share link] |
| [Pick A v]          vs          [Pick B v]  |
| stat A   ====|====   stat B                 |
| [Season by season graph]                    |
| [Powerplay | Middle | Death]                |
+---------------------------------------------+
```

| Other screen | Contents |
| --- | --- |
| Timeline | Seasons in order with champions |
| Season | Points, matches, top performers |
| Player and Team profiles | Career stats, charts, phases |
| Chat | Question box, answers, “View card” button that opens the popup |
| Live | Current score, last updated, link to a full scorecard |
| Sign in | Continue with Google |

## Free tools and limits

Everything can run at no cost; the tight spots are chat and live-score requests. Limits checked on 28 December 2026.

| Use | Tool | Free limit that matters |
| --- | --- | --- |
| Database | Neon | 1 GB per project, 100 compute hours a month, sleeps after 5 idle minutes ([limits](https://neon.com/faqs/free-plan-limits-and-quotas)) |
| Backend | Render | 750 hours a month; sleeps after 15 idle minutes, about 1 minute to wake ([limits](https://render.com/docs/free)) |
| Frontend and 3D files | Cloudflare Pages | 500 builds a month, 20,000 files, 25 MiB per file ([limits](https://developers.cloudflare.com/pages/platform/limits/)) |
| Chatbot | Gemini API | Limits are set per project; check them in AI Studio |
| Chatbot backup | Groq | 10 requests a minute, 100 a day on main chat models ([limits](https://console.groq.com/docs/rate-limits)) |
| Live scores | CricketData | 100 requests a day ([pricing](https://cricketdata.org/pricing/)) |
| Code and checks | GitHub and GitHub Actions | Free for public repositories |

Gemini Pro subscribers can claim [$10 a month in Google Cloud credits](https://developers.google.com/profile/help/benefits) for paid API use. This needs billing set up, so add a budget alert; an alert warns but does not stop charges. Start with a free key.

## Roadmap

*Diagram: Version 1 takes about 31 weeks (roadmap · 10 phases over 31 weeks)*

Week 1 · Week 11 · Week 21 · Week 31\
0\. Setup and first deploy\
1\. Data import\
2\. Timeline and seasons\
3\. Dashboard\
4\. Live scores\
5\. Trends, player and team pages\
6\. Rivalry and sharing\
7\. 3D player popup\
8\. Chatbot\
9\. Login, polish, launch

The 31 weeks are an estimate at 15–20 hours a week. Phases move only when their “done” tests pass.

| Week | Tasks | What you learn |
| --- | --- | --- |
| 1 (from 28 Dec 2026) | Install tools, set up repository, hello React and Spring Boot | Project setup, Git |
| 2 | One API call from React to Spring Boot; Neon connection | How frontend, backend and database talk |
| 3 | Deploy the hello app; set up automatic checks | Deployment, GitHub Actions |
| 4 | Explore Cricsheet files; create tables | JSON, SQL table design |
| 5 | Import matches and balls | Java file reading, batch inserts |
| 6 | Team, venue and season aliases; player names | Data cleanup |
| 7 | Gap report; check totals against scorecards | Testing data |
| 8 | Season API and timeline page | REST APIs, routing |
| 9 | Season page | SQL grouping |
| 10 | Mobile layout and themes; redeploy | Responsive CSS |
| 11 | Key numbers and team wins | Chart library |
| 12 | Run and wicket leaders, player growth | SQL window functions |
| 13 (from 22 Mar 2027) | Live endpoint with caching | Caching, outside APIs |
| 14 | Live panel and failure messages | Error handling |
| 15 | Strike rate, economy, toss, venues | Cricket statistics in SQL |
| 16 | Season filter and speed-up | Summary tables, indexes |
| 17 | Player search and profile | Debounced search, paging |
| 18 | Team profile | Reusable components |
| 19 | Batter vs bowler matchups | Joins |
| 20 | Auction price import and history | Matching records across sources |
| 21 | Compare two players or teams | Page state |
| 22 | Phase analysis graphs | Deeper aggregation |
| 23 | Shareable links | URL parameters |
| 24 | Move the 3D player into React | Three.js basics |
| 25 | Jersey colours, names, popup, fallback image | 3D performance on phones |
| 26 | Define chatbot queries; connect Gemini | Tool calling |
| 27 | Chat screen with “View card” | Chat interfaces |
| 28 | Test questions, request limits | Testing AI answers |
| 29 | Google sign-in | Spring Security |
| 30 | Favourites and saved comparisons | Authorisation |
| 31 | Accessibility, speed, README, demo | Release checklist |

## Risks, open questions and Version 2

The biggest risks are data cleanup and the free limits.

| Risk | What we do |
| --- | --- |
| IPL names and marks belong to their owners; [brand guidelines](https://testcf-documents.iplt20.com/bcci/documents/1680174721009_Brand&ContentProtectionGuidelines.pdf) restrict unlicensed use | Plain text only, “not affiliated with BCCI or IPL” note; consider a title without “IPL” |
| Chat limits run out | Limit questions per visitor; show a clear message |
| Backend takes a minute or more to wake | Show a loading message |
| Free plans change | Recheck limits before each deploy |
| 3D is slow on cheap phones | Load only when the popup opens; flat image fallback |

Open questions:

- [ ] Title decided: T20 Time Machine. Rename the GitHub repository too?
- [ ] Where do auction prices before 2018 come from, if wanted later?
- [ ] Does the free live-score plan cover the matches we need? Test in week 13.

**Version 2:** Match Replay, Dream XI Across Eras, Guess the Player, quizzes and streaks, Hindi, Kannada and other languages.
