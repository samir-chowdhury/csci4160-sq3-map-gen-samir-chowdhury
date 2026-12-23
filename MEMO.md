# SQ4 memo — a generator you can trust

Half a page to one page in total, in your own words. Use your own numbers from
the `T` report.

## 1. What your check guarantees

What does `reachable` guarantee about every map your generator ships? Name one
thing a player could still dislike that it does **not** catch.

Every map my generator ships guarantees that the player can walk from the start
to the exit, moving only up, down, left and right across floor cells. What it
does not catch is a path that is short and boring, because the check is only
pass/fail: it asks whether a path exists, not whether the path is any good.
Across seeds 1–1000 the shortest start-to-exit walk was 29 steps (seed 40) and
the longest was 100 (seed 976), and 121 of the 1000 maps were under 40 steps.
The check passes all of them the same way, so about one map in eight could feel
like a quick walk down to the exit with nothing to explore.

## 2. Re-roll or repair?

Paste your `T` report with `REPAIR` off and with `REPAIR` on. What changed, and
why? With `REPAIR` on, is the reachability check still needed? Explain.

With `REPAIR` on, maps accepted on the first try went from 15.7% to 21.9%, and
the average number of rejections went from 5.868 to 3.588. This is because after
`keep_largest` only one cave is left, so `first_floor` has to pick the start and
the exit from that same cave, and the exit can never be cut off. Rejections did
not drop to zero because my Part E treasure rule still rejects maps: with Part E
switched off, `REPAIR` off gave 0.357 rejections on average and `REPAIR` on gave
0, with all 1000 seeds accepted on the first try. I would still keep the
reachability check. It costs one flood fill per map, and it protects against
future changes: if `keep_largest` broke, or the exit were picked differently
(for example a random floor cell before repair), the check would catch it. With
repair working it should never fail, so if it ever does, that points to a bug.

`REPAIR` off:

```text
--- test report: seeds 1..1000   FILL 0.45   passes 4   REPAIR false   MAX_TRIES 100 ---
accepted on first try : 157 / 1000 (15.7%)
average rejections    : 5.868
worst seed            : 415 (30 re-rolls)
gave up after 100 tries: 0
```

`REPAIR` on:

```text
--- test report: seeds 1..1000   FILL 0.45   passes 4   REPAIR true   MAX_TRIES 100 ---
accepted on first try : 219 / 1000 (21.9%)
average rejections    : 3.588
worst seed            : 305 (30 re-rolls)
gave up after 100 tries: 0
```

## 3. Your content (Part E)

Which option did you pick, and what is the rule? Give one seed where the rule
rejected a map and say what was wrong with it.

I picked Option 1, treasure far away. I place 5 treasures on random floor cells,
using their own generator so placing them never changes the caves. The rule is
that every treasure must be reachable and at least 25 walking steps from the
start, measured with a BFS rather than a straight line, since walls can make a
treasure that looks close a long walk away. With `REPAIR` on, seed 42 passed
the reachability check (the exit is 49 steps away) but was rejected by this
rule: treasure 5 at (41, 4) was only 7 steps from the start, while the other
four were 28 to 48 steps away. A treasure that close is found without any
exploring, so the generator re-rolled to seed 43.

## 4. One knob

Paste the `T` report for the other `FILL` value you tried. What does `FILL` do
to the caves, and what does it cost in rejections?

`FILL` is the chance that each cell starts as wall. Raising it from 0.45 to 0.50
gives less floor and more broken-up caves: averaged over seeds 1–1000, floor
after smoothing fell from 1042 to 727 cells (of 1920), and the number of
separate caves rose from 2.6 to 7.0. After repair keeps only the largest one,
just 455 floor cells are left instead of 961, so there is far less room to
spread 5 treasures 25 steps from the start. That shows in the rejections:
first-try passes fell from 21.9% to 9.4%, the average rejections rose from
3.588 to 9.340, and the worst seed needed 48 re-rolls instead of 30.

```text
--- test report: seeds 1..1000   FILL 0.5   passes 4   REPAIR true   MAX_TRIES 100 ---
accepted on first try : 94 / 1000 (9.4%)
average rejections    : 9.340
worst seed            : 650 (48 re-rolls)
gave up after 100 tries: 0
```

## 5. Your Main Quest

What could your own game generate this way, and what should stay hand-made?
What would its check be?

My Main Quest is a top-down roguelike with procedurally generated maps, so this
pipeline fits it almost directly: each floor's layout could come from a seeded
cave generator like this one, and enemies, loot and the exit could be placed
afterwards with their own generator, the same way I placed treasure in Part E.
What should stay hand-made are the parts that need a designer's intent: the
first floor that teaches the controls, the boss rooms, and any set-piece room
where the layout is the challenge. A random cave can't guarantee a fair boss
fight or a clear tutorial. The check would extend what I built here: the exit
and every required item must be reachable from the start, no enemy may spawn
within a few steps of the player's start (so the player isn't hit before they
can react), and loot should be a minimum walking distance away so the player
has to explore to find it. A floor that fails any of these is re-rolled.

## AI disclosure

Which tools did you use (if any), and for what? "None" is a valid answer.
Disclosure is never penalized.

| tool / model | what you used it for |
|---|---|
| Claude Code (Claude Opus 5.5) | Wrote the code for TODOs A–F in `map_gen.odin`, ran the 1000-seed test reports, and explained the flood fill code to me. |