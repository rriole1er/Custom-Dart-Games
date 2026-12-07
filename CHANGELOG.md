# Changelog

All notable changes to Custom Dart Games are documented here.

## [Unreleased]

- Added this changelog from the repository history.
- Added response verification to finished-game result saving, with visible retry feedback when a save fails.
- Fixed Scram 2vs1 turn cancellation so the attacker/stopper order is restored correctly.
- Added a per-turn attacker total to Scram, shown only during attacker turns.
- Added swipeable player carousels to multiplayer game screens.
- Updated Geo Jura with total-score keypad entry, optional segment entry, and step-back navigation.

## 2026-10-15

- Refined the UI and UX across the game screens and player views.
- Added shared game interaction and turn-handling behavior.
- Fixed countdown, Ozone, Scram, navigation, and player-display issues.
- Updated application configuration and project documentation.

## 2026-07-27 to 2026-07-28

- Added the Geo Jura game and game caching.
- Completed pre-release cleanup and added project licensing documentation.
- Refactored comments, abstractions, and frontend structure.

## 2026-07-24

- Added Ozone and its variant.
- Added Killer and improved player selection for variant games.
- Added Scram attacker scoring and fixed Scram bull handling.
- Reworked Purple Stain scoring and display behavior.

## 2026-07-23

- Added the Purple Stain game.
- Added Scram and Purple Stain variations.

## 2026-07-20 to 2026-07-22

- Added game rules and best-score handling for turn-based games.
- Refactored shared game abstractions and added Cricket.
- Added Clock and Fast Clock games.
- Added Baseball and Ballbase games with related logic and display refactoring.

## 2026-07-17

- Added 501, 301, and 101 game logic.
- Added countdown registration and best-score tracking.

## 2026-07-16

- Added the play page and player selection flow.
- Added the leaderboard and basic application menu.

## 2026-07-15

- Created the initial Spring Boot application.
- Added the core user, game, and user-game statistics domain models.
- Added repositories, database configuration, seed data, and the initial home page.