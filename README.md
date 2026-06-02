# King Zazz's Algorithm

King Zazz's Algorithm is a deterministic grid prediction game.

Matchy moves through a space grid by following a hidden-but-learnable program. The grid contains strange space shapes, obstacles, and rule objects. Each daily challenge gives those objects a fresh meaning, but the logic is always deterministic.

## Core Loop

1. A daily grid is generated.
2. Matchy starts on the grid with a position and facing direction.
3. The game reveals today's rule key: which shapes trigger which commands.
4. Matchy executes 3 visible moves.
5. The player predicts where Matchy will be after the next 3 moves.
6. The game reveals the result.
7. The player wins by making 3 correct predictions.

## Design Goal

The game should feel like decoding King Zazz's scrambled rules of reality. The player is not guessing randomly; they are reading the board, applying the rules, and predicting the algorithm.

## First Milestone

Replace the current random-flight guessing prototype with a deterministic algorithm simulator:

- Grid-based movement.
- Matchy's position, facing direction, and simple memory state.
- Space shapes mapped to commands for the current challenge.
- A prediction phase where the player selects Matchy's future tile.
- Daily seed generation so all players can play the same puzzle.
- Backend validation so submitted scores cannot be trusted only from the client.
- Daily leaderboard, streak tracking, and friend challenge sharing.

## Initial Command Vocabulary

Start small. Suggested first commands:

- Move forward
- Turn left
- Turn right
- U-turn
- Wait
- Jump forward
- Bounce off blocker
- Store value in Matchy's brain
- Branch based on stored value
- Skip next command

## Daily Challenge Rules

Each daily challenge should be generated from a seed:

- Board layout
- Matchy's start position and facing direction
- Shape set
- Shape-to-command mapping
- Obstacles
- Correct answer path

The same seed must always produce the same puzzle.

## Backend Goals

The backend should be the source of truth for daily results:

- Validate submitted guesses against the daily seed.
- Store daily score, completion time, guesses, and win/loss result.
- Maintain global daily leaderboards.
- Track player streaks.
- Support shareable friend challenge links.
- Avoid exposing the full answer path before the player completes the challenge.

## Repos

- Public design and issue tracker: https://github.com/Silverware-Games/king-zazz-issues
- Private implementation repo: https://github.com/Silverware-Games/KingZazz.com

## Public Tracker

This repo is the public design and issue tracker for the project. Implementation work happens in the private implementation repo, while this repo stays focused on design clarity, milestone planning, and public progress tracking.
