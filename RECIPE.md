# Pitwall

A pane beside your coding agent that reads like the timing screen on an F1 pit wall. It shows the live Claude Code session in that terminal's folder: how much context is left before the model gets worse, whether the prompt cache is warm, what the session has cost, the output per minute, what each subagent is doing, which skills the output went to, how fast each tool answers, and the latest tool calls. The agent is the car and its subagents are the pit crew. `ctrl-shift-m` opens it to the right of the focused terminal, a third of the width.

![Pitwall](preview.png)

## What you see

One column on the theme's background, in the theme's text colour, 12px type. Numbers use the person's terminal font (`settings().font_family`). Top to bottom:

1. **Header.** Padding 8px top, 7px bottom, 10px sides, then a 1px theme-border line under it.
   - Row 1, 18px tall:
     - The badge: the 14×14 mark image (a forward-leaning cyan `#00c8dc` prompt chevron, a white chequered flag, a purple `#b266ff` bar, all on a `#16181d` rounded tile) and `PITWALL` in 11px bold italic. It sits on the foreground at 9% (`#…17`) with radius 2.
     - The state pill: an icon and its name (`THINKING`, `TOOL Bash`, …) in 10.5px bold. It's tinted with the state colour at 15% (`#…26`) and drawn in that colour. Below 360 units wide, only an 18×18 icon shows.
     - A gap, then the layout switch: two 20×18 icon buttons inside a 1px border.
     - `LAP 7`: `LAP` in 10px dim, the count in 12px bold.
     - The race clock `00:45:16` in 12.5px bold.
     - A 13px gear.
   - Row 2: the session title in 13px semibold, truncated. On the right, the model without its `claude-` prefix (`opus-5-5`) in 11px cyan `#00c8dc`.
   - Row 3, only when it has something:
     - `▶ <skill>` (10.5px semibold) while the agent runs a skill.
     - On the right, in the bars layout, the plan limits `5H 9% · 4h00m  7D 12% · Fri`: labels 10px bold dim, shares 11px bold in their zone colour, times 10px dim.
   - Below 280 units, `LAP` and the clock move to a row of their own and the model is hidden.
2. **Gauges**, padding 7px by 10px. Two layouts:
   - **Bars** (the default). Two 18px rows, `FUEL` and `TYRES`. Each row has:
     - a 64px label (11px stroke icon plus 10.5px bold name, muted);
     - a 9px bar with radius 2 on the foreground at 9%;
     - a right-aligned readout, 196px wide (92px below 300 units): an alarm chip, the value in 12px bold in the gauge colour, and a 10.5px dim detail that truncates first.
   - **Tiles.** A 9px bold dim heading `DRIVER` with `SESSION` and `WEEK` tiles, then `CAR` with `FUEL` and `TYRES` tiles. Two tiles per row with a 6px gap (one per row below 300 units).
     - Each tile: radius 4, the foreground at 3%, padding 6×8.
     - Top line: icon in the gauge colour, 10.5px bold label, chip, then the value in 18px bold on the right.
     - Then a 6px bar, then one 10.5px dim detail line.
   - **Chips:** 14px tall, 9px bold, radius 2, a 1px outline and text in the zone colour. A red chip is solid red with white text and pulses its opacity between 0.35 and 1 every 700ms.
3. **TELEMETRY**, a section header, then:
   - A 46px column chart, one bar per minute for the last 60 minutes (30 below 260 units). The car is cyan `#00c8dc` and the crew is papaya `#ff8700`, stacked on the car. The current minute is full colour, earlier ones 70%. An empty minute is a 1px line at 15%. The chart hides when the pane is shorter than 520 units.
   - Under it, `-60m` … `car`/`crew` swatches … `now`, in 9.5px dim.
   - A row of five cells: `COST`, `OUTPUT`, `C.READ`, `C.WRITE`, `THINK`. Each has a 9.5px dim label over a 13px bold value. Below 330 units they sit three, then two.
   - With subagents, a 1px line and `CAR OUT` (cyan), `CREW OUT` (papaya), `TOTAL OUT`.
4. **Upper panel**, only when there are subagents or skills. Tabs `PIT CREW` and `STRATEGY`.
5. **Lower panel**, filling the rest of the pane, at least 160 units tall. Tabs `TIMING TOWER` and `TEAM RADIO`.

**Section headers** are 22px tall on the foreground at 6% (`#…0f`). Each title has a 3px bar on its left (the foreground colour when selected, empty when not), a 12px stroke icon, the title in 11px bold italic, and a count in 10.5px. A dim note sits on the right, such as `76 calls · 5 tools`. Unselected titles are dim. Column heads are 18px tall, in 9.5px dim. Rows have 10px side padding and 6px gaps, and every second row is tinted with the foreground at 3%.

| List | Row | Columns (right-aligned numbers, widths in units) |
| --- | --- | --- |
| `PIT CREW` | 34px, newest first | status light (8px dot): green pulsing while running, dim at 60% when done, an outlined ring when parked. Task (semibold, muted when not running) over `model·effort · top tools` (10px dim). `OUT` 44 bold, `CTX` 40 in the agent's own fuel-zone colour, `C.READ` 46, `CALLS` 36, `ERR` 26 (red bold when above 0), `TIME` 54 (yellow while running). |
| `STRATEGY` | 20px, most output first | skill (semibold) with its plugin as a 10px dim tag, `STARTED` (`typed 1 · model 2 ✗1 · read 3`), `REQ` 30, `OUT` 44 bold, `SHARE` 84 (a 7px cyan/papaya bar and a percent). A skill with no output is drawn at 45% opacity. The running skill is yellow with `▶`. |
| `TIMING TOWER` | 20px, most calls first | `P` 16 (dim position), `TOOL` (semibold), `CALLS` 38, `ERR` 26, `LAST` 50, `AVG` 50, `MAX` 50 (muted). `LAST` is purple `#b266ff` for the tool's best, green `#00d664` when no slower than average, otherwise yellow `#ffd600`. A running tool is yellow with `▶`. |
| `TEAM RADIO` | 20px, newest first, no column head | time `15:50:50` 56 (dim), tool (semibold, 36–96 wide to fit the longest name), target (muted, truncated), status 28 (`OK` green, `ERR` red, `RUN` yellow, `DNF` dim), duration 50. |

Accent colours: red `#e10600` (alarms and errors only), purple `#b266ff`, green `#00d664`, yellow `#ffd600`, cyan `#00c8dc`, blue `#4096ff`, papaya `#ff8700`. Surfaces and text come from `theme()`.

| Gauge | Value | Colour, chip | Detail |
| --- | --- | --- | --- |
| `FUEL` | context left, `81%` | green below 150k tokens used, yellow `NEAR DUMB` (narrow: `~DUMB`) from 150k, papaya `DUMB ZONE` (`DUMB`) from 200k, red `DEEP DUMB` (`DEEP`) from 500k | `7.8k to ~dumb`, the tokens to the next zone, or `612k ctx` past the last one. The bar has a 2px tick where each zone starts: a gap in the fill, or the zone's colour on the empty track. |
| `TYRES` | cache hit rate, `98%` | `WARM` green, `COOL` yellow, `COLD` blue `#4096ff`, or a red pulsing `BURNING` after an expensive expiry | `cold in 59m`, or a red bold `$4.80 in 3m`, or `rewrite $4.80` |
| `SESSION`, `WEEK` | share of the plan used | green, then `HALF USED` yellow from 50%, `RUNNING LOW` papaya from 75%, `LIMIT NEAR` red from 90% | `resets 19:20 · 4h21m`, `resets Fri 15:00`, `reset`, or `no data` |

## How it behaves

- **Polling.** Every 1500ms the mod runs the pitwall binary as `pitwall snapshot --cwd <folder> --json` and draws the answer. An answer identical to the last one causes no redraw.
- **States.** The header's state pill follows the agent:

  | Agent | Pill |
  | --- | --- |
  | working, thinking | green brain, `THINKING`, pulsing |
  | working, running a tool | yellow wrench, `TOOL <name>`, pulsing |
  | its subagents still running | papaya crew icon, `CREW AT WORK ×n`, pulsing |
  | done, waiting for the next prompt | dim pause icon, `IDLE` |
  | idle for a while | dim P sign, `PARKED · 2h ago` |
  | blocked on a permission prompt | shows as `TOOL <name>`: the call is still open |

  The pulse runs opacity from 0.5 to 1 every 1000ms.
- **Other screens.**
  - Before the first answer, the body shows `CONNECTING` in 20px bold italic dim.
  - If the folder has no session, it shows `NO SIGNAL` in red, `Waiting for a Claude Code session in`, and the folder.
  - If the binary fails or is missing, a red box adds the error, including how to install the binary.
- **Clicks.**
  - A dim tab title shows that list. The pick is remembered per panel in `localStorage`. A new pane starts on `PIT CREW` and `TEAM RADIO`.
  - The layout switch toggles bars and tiles, also remembered.
  - The gear opens the settings form in place of everything below the header, and turns bright while open.
- **Hovers.** Tooltips give the details that rows have no room for:
  - the state's name when only the icon shows;
  - the folder, on the title;
  - each plan window's full reset;
  - `COST` split into car and crew;
  - each crew row: type, requests, tokens, context, top tools;
  - each skill row: starts, files read, requests, tokens, first and last time.
- **Panel sizes.**
  - With both tabs, the upper panel is 216 units tall (tab strip 22, column head 18, five 34px rows, a 6px gap), whichever tab shows, so switching never moves the lower panel.
  - With one tab, it fits that tab's rows, up to 216.
  - It shrinks to 114 when the pane is short.
  - Each table scrolls in place with an always-visible scrollbar.
  - A tab exists only when its list has rows. `TEAM RADIO` always exists.
- **Narrow panes.** Breakpoints are in element units, the window width divided by the zoom. Below 280 the tab counts go, and below 200 the tab titles shorten (`CREW`, `TOWER`, `RADIO`). Columns drop as the pane narrows:
  - crew: `CALLS` <426, `C.READ` <386, `TIME` <336;
  - strategy: `STARTED` <400 (below 480 it names only the kinds that happened), the share bar <290, `REQ` <250, `SHARE` <210;
  - tower: `MAX` <370, `LAST` <310, `AVG` and `P` <250;
  - radio: the time <330, the duration <250.
- **Opening at a third.** A split gives the new pane half the width. With the prop `fit: "third"`, on its first size report the pane moves its own left border right by a third of its width, leaving a third of the pair. It does this once per pane id, remembered in `localStorage` under `fitted`, so later drags and app restarts keep their width.
- **Settings form.** It replaces the body: a section header `ALARM SETTINGS` with the settings file's path, a 10.5px muted line on how tokens are written, and one row per threshold.
  - Each row has a 3×26 colour bar (none, yellow, papaya, red, red), the title in 11px bold italic, a wrapping 10px dim hint with the default, and a 92×26 input.
  - A changed field shows `EDITED` in cyan and gets a cyan border.
  - A wrong field shows its reason in red bold and gets a red border. The reasons are not a number, or a fuel threshold above the next one.
  - `FUEL ZONES PREVIEW` paints a 10px bar of the zones at the typed values, red on the left and green on the right, with a legend.
  - The footer has `BACK`, `RESET TO DEFAULTS` and `SAVE`. SAVE is filled with the foreground colour and has background-coloured text. It is disabled while a field is wrong.
  - Enter or SAVE runs `pitwall settings set k=v …` and shows a green or red note.
  - With unsaved edits, the first BACK (or gear) warns and turns into `DISCARD`.

## Built from

- **One mod, `mods/pitwall/`.**
  - `mod.json` is `{ "place": "none", "title": "Pitwall" }`. It joins no layout; panes open it with `pane.split {direction: "right", mod: "pitwall"}`.
  - `main.js` exports a `View` class. It builds with `div`, `image` and `svg` from `gpui-kit`, and `v_flex`, `h_flex`, `Scrollbar`, `InputState` and `Input` from `gpui-base`.
  - It uses `exec`, `focused`, `panes`, `spaces`, `home`, `props`, `run`, `settings`, `theme` and `checking` from `herdr`.
- **Props.** All optional:
  - `cwd`: the folder to watch;
  - `fit: "third"`;
  - `gauges: "resume" | "detailed"`;
  - `upper: "crew" | "strategy"`;
  - `lower: "tower" | "radio"`;
  - `settings: true`.
- **Commands.** It calls `pane.resize {direction: "right", pane, px}` once, for `fit`.
- **Folder.** Without a `cwd` prop, the folder is read once in `init()`: the focused pane's cwd, else the agent terminal in the focused tab, else any terminal there, else the space's folder, else home.
- **The program it runs: the pitwall binary**, from [gio1612/herdr-pitwall](https://github.com/gio1612/herdr-pitwall), a Rust program. Install it with `herdr plugin install gio1612/herdr-pitwall`, which clones and builds it.
  - The mod reads its JSON from `pitwall snapshot --cwd DIR --json`, and the form uses `pitwall settings [set KEY=VALUE…]`.
  - The binary reads `~/.claude/projects/<folder>/*.jsonl` and writes only `~/.cache/pitwall` and `~/.config/pitwall/settings.json`. It makes no network calls.
- **Finding the binary.** `/bin/sh -c` checks these in order, once per mod copy:
  1. `~/Projects/pitwall/target/release/pitwall`;
  2. `<plugin_root>/target/release/pitwall`, with `plugin_root` read for `"plugin_id": "pitwall"` from `${XDG_CONFIG_HOME:-~/.config}/herdr/plugins.json`;
  3. `~/.cargo/bin/pitwall`;
  4. `command -v pitwall`.
- **Art.** 20 stroke SVGs in `icons/`, drawn with `svg()` in the text colour:
  - sections: `telemetry`, `crew`, `strategy`, `tower`, `radio`, `settings`;
  - gauges: `fuel`, `tyres`, `session`, `week`, `driver`, `car`;
  - states: `state-thinking`, `state-tool`, `state-idle`, `state-parked`, `state-connecting`, `state-no-signal`;
  - the layout switch: `mode-resume`, `mode-detailed`.

  `mark.svg` is the one full-colour image, drawn with `image()`.
- **Key.** `keys.json` binds `ctrl-shift-m` to the right split with `fit: "third"`.

## Watch out

- The mod draws but does not compute. Every number, zone and threshold comes from the binary's JSON. Without the binary the pane shows `NO SIGNAL` with install instructions. Its alarm thresholds (150k, 200k, 500k tokens, $1) live in `~/.config/pitwall/settings.json`, not in the mod.
- `svg()` and `image()` paths resolve against the app's folder, so icons are `mods/pitwall/icons/<name>.svg`. Renaming the mod's folder breaks every icon. Change the `ICONS` constant with it.
- `on_size_change` reports window pixels while element sizes are scaled by the zoom. Divide by `settings().zoom` before comparing with breakpoints, and pass element units to `pane.resize`.
- `pane.split` has no size option, and focus stays on the terminal after the split. The mod finds its own pane as the one `pitwall` pane in the focused tab that it has not fitted. With two unfitted ones there, it skips the resize.
- `herdr-app check` runs `init()` for real. Return before `exec` and the timer when `checking()` is true, or the check spawns the binary.
- `localStorage` is shared by every copy of the mod, so picked tabs and the layout are the last pick of any pane.
- The chips are outlines on purpose. A solid chip next to a bar of the same colour reads as the bar's end.
- Red means alarm or error only. The brand, the selected tab and the buttons stay neutral.
- `TEAM RADIO` shows the 30 calls the JSON carries.
- `COST` is an estimate at Anthropic's standard API rates. A subscription doesn't bill per token.
- Linux and macOS only, since it needs `/bin/sh` and a Rust build.

## Done when

- `herdr-app check ~/.config/herdr-app/mods/pitwall` passes and prints no warning about running a program.
- With the binary installed, `ctrl-shift-m` beside a terminal running Claude Code opens the pane at about a third of the pair's width. Within 2 seconds it shows the session title and model, `FUEL` and `TYRES` with values, and the telemetry chart.
- While the agent works, the pill reads `THINKING` or `TOOL <name>` and pulses. After the turn it reads `IDLE`.
- Clicking `TEAM RADIO` shows the latest call at the top within 1.5s of it finishing. Reopening the pane keeps that tab.
- The layout switch toggles bars and tiles. With a plan-usage file present, tiles show `SESSION` and `WEEK`, and bars move them into the header.
- A session past 200k tokens shows a papaya `DUMB ZONE` outline chip and `… to deep`.
- Typing `250k` into `NEAR DUMB` (with `DUMB ZONE` at 200k) shows `must not be above DUMB ZONE`, turns the border red and disables SAVE. Fixing it and pressing SAVE shows `Saved.`.
- A folder with no session shows `NO SIGNAL` and the folder. On a machine without the binary, a new pane shows the red box naming `herdr plugin install gio1612/herdr-pitwall`. A running pane looks the binary up only once, so moving it away later shows the exec error instead.
- Dragging the pane wider, then restarting the app, keeps the dragged width.
