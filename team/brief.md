# MATH-POP product brief

MATH-POP helps children aged 4–9 learn and practice math through games. Give each game a clear learning goal and feedback children can understand as they play. Share language, sound and difficulty preferences and offline access across the app. Each game decides how difficulty affects play.

The first version includes one game, **Number Queue** (`number-queue`). Children explore how different pairs of numbers can produce the same result. Keep the arithmetic, number range, track and themes in this game so future games can use other rules.

These defaults let a team begin without external requirements or reference files. Record any user overrides and freeze the agreed version before implementation. Create original artwork and interactions for this audience.

## Number Queue

### Player and first minute

A child aged 4–9 plays one-handed on a portrait phone. Show a friendly logo, a sample number path and one obvious start action. The sample must not reveal or consume the real round. Offer a theme preview, an integer target from 1 to 10 and either addition or subtraction. Default to forest, addition and 10. Confirm once to roll the real pieces in. Cancelling leaves the last confirmed choices intact.

Tapping a piece fills an equation slot. Tapping the same piece again cancels. For addition, clear two distinct pieces only when their sum equals the target. For subtraction, use their absolute difference. Two pieces may show the same number. Show the result on the right, for example `_ + _ = 10`. For subtraction show the larger number first after both taps. Zero is a normal selectable number.

### Rules and challenge

- Addition uses integers from zero through the target. Subtraction uses zero through ten. Reject invalid operations and noninteger or out-of-range targets before generating stock.
- Count unordered matching value pairs once, including equal-value sums. Use the route and stock table below. The total includes the starting batch and all subsequent arrivals. A straight route is horizontal. Finish every route with a straight segment ending at the exit.
- Use finite, shuffled stock. Use the same batch size for the opening and after clearing the whole visible queue, capped by remaining stock. With survivors and stock, continue admitting pieces individually by travel distance, even if a pair is already available. Finish batch entry with the tail 32 units from the entrance. Leave 56 units between centers, so the first ordinary arrival needs another 24 units of travel. Block selections and ordinary arrivals during entry and gap closure. Preserve every surviving ID and value when closing gaps. A valid choice must keep the round solvable. For overlapping subtraction pairs, partition stock into phases with unambiguous partners and prove each phase can complete. Never silently replace a stranded piece. Avoid predictable adjacent answers where alternatives exist.
- Display cleared count over total. A correct answer clears two pieces with brief positive feedback. A wrong answer shakes the selected pieces and equation, with a reduced-motion alternative. Avoid blocking text popups, shame and permanent loss. Track cleared pieces without a separate points system.
- Win when the last pair clears and no stock remains. Lose when the leading center reaches the exit rim, 26 logical units before the path endpoint. Show the visible pieces falling into the exit before the loss dialog. With reduced motion, show a clear static transition before the result. Provide pause, resume, restart and replay. From pause, one tap on Restart opens round setup directly without a confirmation or an intervening home screen. Preselect the previous theme, target and operation. Cancel returns to the sample board. Start begins a fresh round with the selected options. Reset timers, selections and costs on restart. Replay from either result returns to the sample board.

| Distinct matching pairs | Total pieces | Turns | Reference `routeLength` (SVG units) | Opening and empty-queue batch |
| --- | --- | --- | --- | --- |
| 1 or 2 | 10 | 0 | 212.00 | 2 |
| 3 | 20 | 1 | 493.08 | 6 |
| 4 | 30 | 2 | 758.16 | 6 |
| 5 | 40 | 2 | 758.16 | 6 |
| 6 or more | 50 | 3 | 960.24 | 6 |

### Pace and motion

Design each route to match the reference length on a **360 × 640** board. Measure `routeLength` along the centerline from the entrance to the path endpoint, including every turn. Each reference U-turn is a semicircle of radius 50 and contributes `50 × π` units. For example, the three-turn route has 489 straight units plus `150 × π` curved units.

The table rounds lengths to two decimals. Use the actual SVG path's `getTotalLength()` for capacity and progress. Only the loss threshold uses `routeLength - 26`. Use a single simulation clock, 52-unit pieces and 56 units between packed centers. Scaling the board must not change the pace.

| Difficulty | Base speed in units per second | Relative speed |
| --- | --- | --- |
| Easy | 112/15 (about 7.47) | 80% |
| Medium (default) | 28/3 (about 9.33) | 100% |
| Hard | 56/5 (11.2) | 120% |

Difficulty changes only normal travel speed. Keep the same stock, track, entry and penalty timings. A short queue moves faster early in the route. For reproducible pacing:

1. Let `capacity = max(2, floor(routeLength / 56) + 1)`. Let `space` be `(capacity - max(1, liveCount)) / (capacity - 1)` clamped to 0 through 1.
2. Let `progress` be the head's distance divided by route length, clamped to 0 through 1. Normal speed is `base × (1 + space × max(0, 1 - progress / 0.75))` before penalties. This gives at most twice the base speed and settles at the base throughout the final quarter. Begin a gradual, non-text danger cue in the last third.
3. Roll each opening or refill batch in over `120 + 80 × batchSize` simulation milliseconds. Close gaps over 300 ms. Cap each advance at 250 ms and discard excess. Pause on loss of visibility. Resume deliberately without catch-up.

### Themes, wrong answers and sound

Make each theme's origin and destination recognizable without reading. Show the cost of a wrong answer immediately, including a static cue with reduced motion. All durations use simulation time. Pause remains available and suspends the cost. For a repeated penalty, reset its deadline from the latest mistake. Do not add the remaining time or compound speed multipliers. Frozen pieces keep moving and have individual unlock times. Speed penalties apply only to normal travel.

| Theme | Story | Wrong answer | Arrival sound (waveform and glide in Hz) |
| --- | --- | --- | --- |
| Forest | Chick and worms | Lock piece input for 1.5 s | Sine 660 to 990 |
| Orchard | Fruit and baskets | Freeze the two wrong pieces for 1.6 s | Triangle 392 to 523 |
| Station | Crates and train | Speed up to 1.75× for 1.8 s | Sine 440 to 554 |
| Energy | Robot and batteries | Lock piece input for 1.5 s | Triangle 740 to 1108 |
| Ocean | Shells and bubbles | Freeze the two wrong pieces for 1.6 s | Sine 262 to 784 |
| Workshop | Blocks and builder | Speed up to 1.65× for 1.8 s | Triangle 294 to 330 |

Sound effects default to **on**. Use short, quiet, locally synthesized effects. No background music. Unlock audio on a start or resume gesture. Play one arrival cue per new piece or batch, with a second higher tone for a rolling batch. Use the same two rising tones for a match, a short descending tone for a mistake and a longer descending tone on falling into the exit across all themes. Play each event once. Stop pending sounds on mute, pause, return to the sample or disposal. If audio fails, continue play and show a localized unavailable message next to the disabled switch without rewriting the saved preference.

## Shared settings

Open Settings from the sample board or via Pause during play. The settings dialog replaces the pause menu without advancing the round. Offer difficulty, language (automatic by default, English, German or Simplified Chinese) and sound. Number Queue has no extra settings.

- Edit a draft. Cancel or Escape discards unsaved edits. Closing returns focus to the invoking control on the sample board or in the pause menu. Do not resume automatically.
- Save commits all preferences. Update language, number formatting and sound immediately. Sample difficulty on start or resume, including when continuing this round. Save locally for future launches, including the installed app. Do not save an active round.
- If the write fails, keep the committed choices for this session and explain the limitation in the open dialog. Allow another save or closing without undoing already committed choices.

## App delivery targets

Produce a responsive Vue 3 and TypeScript PWA with English, German and Simplified Chinese catalogs, automatic locale matching and English fallback. Make it playable with touch and keyboard. At 320, 360 and 390 CSS pixels and at tablet width, keep digits legible, controls reachable, dialogs scrollable and the board free of accidental overlap. Verify visible focus, contrast and reduced motion.

Keep the app status button visible in the header and inactive while a dialog or transition owns input. Show one state in priority order: offline preparation failed, update available when allowed, install or installation help, installed. The panel shows offline readiness and every applicable action. Opening it during play pauses the game. On close, return to pause if a round was running. Otherwise return focus to the status button on the sample board. Offer updates only on the ready screen with explicit confirmation.

Support installation where available and offline relaunch after first successful caching. Provide a separately built Vue recovery entry and a static hint with a native retry action that works even without JavaScript. Use local assets. Target 250 KB of gzipped initial scripts and styles and 3 MB of essential offline assets. Report actual sizes separately from estimates.

Keep the default project local. Exclude backends, accounts, ads, payments, remote rankings, telemetry, additional games and public deployment. Keep game-specific logic isolated for future games.
