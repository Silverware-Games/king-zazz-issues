# King Zazz's Algorithm

King Zazz's Algorithm is a short-form deterministic prediction game about reading a pattern, learning its logic, and outsmarting King Zazz.

King Zazz has slipped a scrambled algorithm into Matchy's navigation system. Matchy is not moving randomly. She is following a hidden-but-learnable program. The player's job is to watch what happens, understand the pattern, and predict where Matchy will land next.

## Game Promise

The game should feel like decoding a mischievous little machine.

A good round should make the player think:

> I see what King Zazz is doing. I can beat this.

The player should lose because they misunderstood the pattern, not because the board was too hard to read.

## Design Pillars

### 1. Deterministic, not random

Every challenge is generated from a stable seed. The same seed always produces the same board, movement pattern, and answer path.

### 2. Readable prediction

All information needed to solve the puzzle should be visible, understandable, and learnable. The challenge is pattern recognition, not deciphering the interface.

### 3. Failure teaches

A wrong prediction should help the player improve. The game should show what happened, where Matchy went, and which assumption the player may have missed.

### 4. Complexity grows gradually

The first puzzles should be obvious enough to build trust. Later puzzles can become harder, but only after the player has confidence in how to read the board.

### 5. Character gives the puzzle meaning

This is not an abstract grid test. King Zazz is causing trouble, Matchy is trapped in his algorithm, and the player is learning how to break his logic.

## Current Core Loop

1. A challenge loads from a daily seed or shareable seed.
2. Matchy starts on the board.
3. The game shows three visible Matchy steps.
4. The player predicts where Matchy will land after the next three steps.
5. The game reveals the simulated path step by step.
6. The player receives clear correct or incorrect feedback.
7. The loop repeats for the planned number of guesses.
8. A final result screen shows the player's performance and offers spoiler-safe sharing.

The exact scoring can be tuned, but the intended rhythm is:

```text
observe, observe, observe, predict, reveal
observe, observe, observe, predict, reveal
```

## Board and Movement Model

The current implementation direction is a flower-of-life / hex-lattice board instead of a square grid.

Matchy can move in six directions:

- North
- South
- North east
- South east
- North west
- South west

Early generated challenges should use a very small movement vocabulary:

- Move 1 tile in a direction
- Move 2 tiles in a direction
- Stop early when blocked by a wall, blocker, or board edge
- Consume the command even if Matchy cannot move

The first version should avoid an overly large command language. The priority is proving that players can learn the pattern and enjoy predicting it.

## Dance / Choreography Direction

The strongest thematic opportunity is to treat the algorithm like a little dance.

Instead of thinking only in technical commands, the player should feel like they are learning King Zazz's routine:

```text
Step 1: two tiles south east
Step 2: one tile north
Step 3: two tiles north east
Repeat, twist, misdirect
```

This can support clearer presentation:

- Movement trails can look like choreography marks.
- Replay can feel like watching the dance again.
- Pattern names can sound playful instead of technical.
- Tutorial levels can teach one "move" at a time.

## Feedback Focus

Recent external feedback identified a clear design direction:

The idea is strong. The story and objective are understandable. The main problem is that the puzzle board can become visually overwhelming, and players may spend too much effort figuring out how to read the interface instead of solving the algorithm.

That makes readability the first major design priority.

### Main readability risks

- Too many visual elements compete for attention.
- Previous positions and relevant clues are not always emphasized enough.
- The difference between observing and guessing can be too subtle.
- After a wrong guess, the player may not know what they missed.
- Complexity can rise before the player has built confidence.

### First readability pass

The next design milestone should focus on:

- Cleaner board hierarchy.
- Stronger observe vs predict state changes.
- Movement trails for recent steps.
- A replay or slow reveal after each prediction.
- Better incorrect-answer feedback.
- A gentler first-run tutorial sequence.
- Removing unexplained UI marks unless they have a clear purpose.

## Milestones

### Milestone 0: Deterministic foundation

Goal: replace the old random-flight prototype with repeatable seeded simulation.

Status: mostly complete in concept and initial implementation.

Key work:

- Deterministic simulator.
- Seeded movement pattern.
- Repeatable answer path.
- Private implementation repo connected.

### Milestone 1: Readability and first-run confidence

Goal: make the current game easier to read without making the puzzle trivial.

Key work:

- Clarify observe mode vs prediction mode.
- Reduce visual clutter.
- Add movement trails or recent-position highlights.
- Add replay after each guess.
- Improve incorrect-prediction feedback.
- Build a tiny onboarding ladder with very obvious patterns.

### Milestone 2: Daily challenge product loop

Goal: make King Zazz playable as a repeatable daily/shareable challenge.

Key work:

- Stable daily seed generation.
- Shareable seed URLs.
- Future-seed lock screen.
- Final score/results screen.
- Spoiler-safe sharing.

### Milestone 3: Server trust and persistence

Goal: stop trusting the client for competitive or persistent results.

Key work:

- Server-side validation.
- Stored daily results.
- Guess history.
- Streaks.
- Daily leaderboard.

### Milestone 4: Expansion

Goal: expand only after the basic pattern-reading game is readable and satisfying.

Possible future work:

- More command types.
- Named dance patterns.
- Friend challenges.
- Alternate King Zazz rule sets.
- More story moments between puzzles.

## Public Issue Tracker Rules

This repository is the public design and issue tracker for King Zazz. Implementation details live in the private repo.

Public issues should be:

- Small enough to finish.
- Written in player-facing language when possible.
- Clear about the problem being solved.
- Clear about what counts as done.
- Free of private implementation secrets.

Good issue format:

```md
## Goal
What player-facing improvement are we making?

## Problem
Why does this matter?

## Proposed Direction
How should we approach it?

## Done When
- Specific, testable outcome.
- Specific, testable outcome.
```

## Repositories

- Public design and issue tracker: https://github.com/Silverware-Games/king-zazz-issues
- Private implementation repo: https://github.com/Silverware-Games/KingZazz.com
