# Plan: T20 Time Machine

Full spec: claude/spec.md (features, "done" tests, data rules, database, API, screens, risks).
Roadmap page: https://claude.ai/artifact/MZ94KCkVpeCgh6Jad7tMaT

## Scope
IPL history explorer: charts, player and team pages, matchups, phase analysis, Rivalry Arena,
shareable links, auction prices (2018 onwards), 3D player popup, data-only chatbot, live scores, login.

## Decisions
- Name on the site: T20 Time Machine. Repository: IPLTimeMachine.
- React + TypeScript (Vite), Java + Spring Boot, PostgreSQL on Neon, Render, Cloudflare Pages.
- Versions checked 28 Dec 2026: React 19.3, Spring Boot 4.2, Java 25. Recheck before use.
- Gemini first, Groq as backup. CricketData for live scores (no scraping of other sites).
- Google sign-in only; no passwords of our own.
- Mac has 8 GB RAM: use Neon directly, no local Docker.
- Plain-text team names, our own jersey design, no logos or real faces,
  "not affiliated with BCCI or IPL" note, data credits.
- Quality and stability come before dates.

## Changes
- 28 Dec 2026: Version 1 shortened from 31 to 28 weeks by merging small weeks.
- 28 Dec 2026: title changed from IPL Time Machine to T20 Time Machine.
- 28 Dec 2026: live scores moved to weeks 13-14 so they can be tested during IPL 2027
  (reported window 27 March to 30 May, not officially confirmed).
- 28 Dec 2026: email and password login replaced by Google sign-in.

## Version 2 ideas
Match Replay, Dream XI Across Eras, Guess the Player, quizzes and streaks, Hindi, Kannada and other languages.
