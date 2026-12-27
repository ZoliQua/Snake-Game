# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [2.3.3] — 2026-12-27

### Fixed

- Vendored kit (`src/arcade/`) updated: on phones (up to 640 px) a long stat label wraps to two lines and its column widens to
  fit it, instead of being cut off with an ellipsis; the German “best” label is “Rekord” (“Bestwert” was cut off at 375 px).

## [2.3.2] — 2026-12-26

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Reversi, Mahjong solitaire and Word guess,
  with their accent colours.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all twenty-one games.

## [2.3.1] — 2026-12-19

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Checkers (Dáma), Sudoku and Nonogram,
  with their accent colours.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all eighteen games.

## [2.3.0] — 2026-11-14

### Added

- Rules dialog with a diagram of how the snake grows (opening it pauses the run).
- Finish early: ends the run on purpose and ranks the current score ("Finished early" on the game-over card).
- Touch controls: swipe on the board, on-screen arrow buttons, tap the board to start; the board and layout fit 360 px portrait phones.
- Full-screen button (CSS full-screen mode on iPhone); `viewport-fit=cover` for the notch.
- README in English, German and Hungarian; the family table lists all fifteen games, including Snapszer.

## [2.2.1] — 2026-11-14

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Minesweeper, Solitaire and Ulti, with their accent colours.
- README: the Zoltan's Arcade family table lists all fourteen games.

## [2.2.0] — 2026-11-09

### Added

- Three languages: English, Hungarian and German, switchable in the top bar / settings and by `?lang=en|hu|de`; the choice is shared across the arcade (`arcade.lang`).
- Dental mode (off by default, shared `arcade.dental`, `?dental=1`): the head is a smiling tooth, the body a row of teeth and the food a toothpaste drop. Presentation only: rules, scores, stats and saves are unchanged.

### Changed

- Numbers use the locale's digit grouping.
- Links now point to https://dulzoltan.hu/arcade/ (the arcade moved to its new domain).

## [2.1.2] — 2026-11-04

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the eleventh arcade game, Texas Hold'em, with its accent colour.
- README: the Zoltan's Arcade family table lists all eleven games.

## [2.1.1] — 2026-11-01

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the tenth arcade game, Nut Sort, with its accent colour.
- README: the Zoltan's Arcade family table lists all ten games.

## [2.1.0] — 2026-10-29

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games — Breakout, Space Invaders and
  Connect Four — with their accent colours; the duel round-score docs mention Connect Four.
- README: the Zoltan's Arcade family table lists all nine games.

## [2.0.0] — 2026-10-25

### Added
- Shared Zoltan's Arcade kit (`src/arcade/`): unified stats, theme, standalone shell and UI.
- Autosave & resume of the run in progress (`arcade.session.snake`).
- `SnakeDemo` attract mode driven by a BFS autopilot, used on the portal landing page.
- `embedded`, `onRunEnd` and `onStatusChange` props (shared `ArcadeGameProps` contract).
- Filling the whole board ends the run as a win.
- Vitest + Testing Library test suite, `npm run check`, GitHub Actions CI.
- Code of Conduct, Contributing, Contributors and Security docs, issue/PR templates.

### Changed
- Score panel, overlay, buttons and settings use the shared arcade design system (dark & light theme).
- High score now lives in `arcade.stats.snake`; `snake.highScore` is kept in sync.
- Base path is relative (`base: './'`), so builds work from any sub-folder.

### Fixed
- `npm run typecheck` checked nothing (it targeted the empty solution tsconfig); it now runs `tsc -b`.
- Keyboard listener was re-attached on every render; game hotkeys fired while typing in inputs or with Cmd/Ctrl held.

## [1.0.0] — 2026-04-21

- First release: 20×20 Snake with speed slider, wall wrap, high score and timer.
