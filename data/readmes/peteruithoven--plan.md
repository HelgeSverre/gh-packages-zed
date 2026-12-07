# Plan for Zed

Plan is a Zed extension that fills in the times of a plan in Markdown and Plain Text buffers, using the durations in the text as hints. It works backwards from an appointment, or forwards from a start time, so you don't have to do the arithmetic yourself.

## How it works

Write the steps of your plan, give each step either a time or a duration, and leave the times you want calculated empty or as `?`:

```text
6 min buffer
? 6 min cycling to Amsterdam Centraal
? 8 min time for coffee etc
14:00 Train to Amersfoort
14:36 Train to Zwolle
? 9 min walking
15:20 Appointment
```

Open code actions in Zed and choose `Calculate times`:

```text
13:40 6 min buffer
13:46 6 min cycling to Amsterdam Centraal
13:52 8 min time for coffee etc
14:00 Train to Amersfoort
14:36 Train to Zwolle
15:11 9 min walking
15:20 Appointment
```

It also works forwards. Every line is a step that starts at its time and lasts its duration, so the next step starts when the previous one ends:

```text
15 min get ready
9:00 5 min leave
20 min cycle
10 min wait
```

becomes

```text
8:45 15 min get ready
9:00 5 min leave
9:05 20 min cycle
9:25 10 min wait
```

A step needs a duration for the next step to be calculated from it. Add a plain last line to get its time too:

```text
22:30 1hr Dinner
90 min movie
45 min walk home
home
```

becomes

```text
22:30 1hr Dinner
23:30 90 min movie
1:00 45 min walk home
1:45 home
```

## Feedback lines

Written times are never changed, so a plan can end up not adding up. Where a step doesn't end when the next one starts, Calculate times adds a feedback line in between:

```text
12:00 15 min preparation A
15 min preparation B
13:00 10 min cycling
14:00 1hr meeting A
14:30 meeting B
```

becomes

```text
12:00 15 min preparation A
12:15 15 min preparation B
[12:30 30 min wait]
13:00 10 min cycling
[13:10 50 min wait]
14:00 1hr meeting A
[30 min short]
14:30 meeting B
```

- `[12:30 30 min wait]` is time left over: the step before ends at 12:30 and the next one only starts 30 minutes later.
- `[30 min short]` means the step before runs 30 minutes into the next one.
- Feedback lines are not part of the plan. Calculate times removes them and adds them again every time, so a feedback line disappears once you fix the times it was about. Only lines in exactly this format are treated as feedback, so `[x] done` or a link is left alone.
- Remove times does not remove feedback lines, but the next Calculate times does.

## Rules

- Every non-blank line is a step. A step **starts at its time** and **lasts its duration** (a duration at the start of the text, after an optional time or `?`). The next step starts at `time + duration`.
- That one rule is solved in both directions. Lines without a time are calculated **forwards** from the previous step when possible, and otherwise **backwards** from the next step (its time minus the duration).
- **Written times are never changed.** They are the fixed points the other times are calculated from. A duration elsewhere in the text, like `14:00 Trein (33 min)`, is ignored.
- A step needs a duration for the next step to be calculated from it. Without one, the chain stops there.
- A line without a time or duration (like `home`) gets a time when the step above it has both. Otherwise it is left alone.
- Blank lines are skipped. Calculations wrap around midnight.
- Times are written as `H:MM`. Indentation and `-`, `*` and `+` list markers are kept.

Supported durations: `6 min`, `6min`, `2 uur`, `2h`, `1.5 hours`, `1,5 uur`, `1h30` and `1 h 30 min`. The units `min`, `minuut`, `minuten`, `minute(s)`, `h`, `hr`, `hrs`, `hour(s)`, `u`, `uur` and `uren` are recognized.

## Actions

- **Calculate times** applies to the selected lines. Without a selection it applies to the block of non-blank lines around the cursor. It only shows up when it would change something.
- **Remove times** removes the time from the start of each selected line, or of the line the cursor is on when nothing is selected. It never touches the lines around it, so you can start over after changing a plan.

```text
9:00 30 min a              30 min a
9:45 15 min b        →     15 min b
c                          c
```

## Local development

This repository pins Rust `1.94.0` via `rust-toolchain.toml` for consistent local builds.
The Zed extension itself is compiled for `wasm32-wasip2`, so make sure that target is installed too.

1. Install the language server binary on your `PATH`:

   ```sh
   cargo install --path language-server
   ```

2. Install the Rust target Zed needs for compiling the extension:

   ```sh
   rustup target add wasm32-wasip2 --toolchain 1.94.0
   ```

3. Install this repository as a dev extension in Zed with `zed: install dev extension`.

4. Test from a saved Markdown or Plain Text file.

## Build checks

```sh
cargo check -p plan
cargo test -p plan-language-server
```

## Ideas

- Show the duration between two timed lines, e.g. the train ride
