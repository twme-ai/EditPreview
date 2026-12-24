<div align="center">

<img width="860" src="docs/banner.png" alt="EditPreview">

"Look before you write" block previews for WorldEdit and FastAsyncWorldEdit.

[![Release](https://img.shields.io/github/v/release/twme-ai/EditPreview?style=flat&color=5fb01a&labelColor=22301a)](https://github.com/twme-ai/EditPreview/releases)
[![Paper 1.21.x](https://img.shields.io/badge/Paper-1.21.x-5fb01a?style=flat&labelColor=22301a)](#setup)
[![WorldEdit 7.4+](https://img.shields.io/badge/WorldEdit-7.4+-5fb01a?style=flat&labelColor=22301a)](#setup)
[![FAWE 2.x](https://img.shields.io/badge/FAWE-2.x-5fb01a?style=flat&labelColor=22301a)](#setup)
[![Java 21](https://img.shields.io/badge/Java-21-5fb01a?style=flat&labelColor=22301a)](#setup)
[![MIT](https://img.shields.io/github/license/twme-ai/EditPreview?style=flat&color=5fb01a&labelColor=22301a)](LICENSE)

<a href="https://github.com/twme-ai/EditPreview/releases/latest"><img height="58" src="docs/download.png" alt="Download the latest release"></a>

[Previews](#previews) | [Setup](#setup) | [Commands](#commands) | [Configuration](#configuration) | [Limitations](#limitations) | [Building](#building-and-testing)

</div>

Put `-pev` behind a WorldEdit command and you see the result before anything is written:

```text
//set oak_planks -pev
```

The blocks appear as a preview with **[Apply]** and **[Cancel]** in chat. Previews are fake blocks sent only to the player who made them. They never touch the world and leave no `//undo` history.

## Previews

| Dry-run | Replace mask |
|:---:|:---:|
| <img src="docs/pev-set.png" alt="A wall of oak planks shown as a preview, with Apply and Cancel in chat"> | <img src="docs/replace-glass.png" alt="Blocks that would be replaced, marked in lime glass"> |
| `//set oak_planks -pev` | `//replace` marks the affected blocks in lime glass |
| **While typing** | **Brush** |
| <img src="docs/typed-walls.png" alt="Glowstone walls previewed while the command is still being typed"> | <img src="docs/brush.png" alt="A gold sphere brush previewed at the crosshair"> |
| `//walls glowstone -pev` before pressing Enter | The next stroke, wherever you aim |
| **Selection flash** | **Magic select (FAWE)** |
| <img src="docs/select-flash.png" alt="A new selection flashing as lime glass"> | <img src="docs/fuzzy.png" alt="A fuzzy selection previewed in gold"> |
| Every new selection flashes for 3 seconds | `//sel fuzzy` and every other selection shape |

| Preview | How it starts | Default |
|---|---|---|
| Dry-run | Add `-pev` or `--pev` to any command that changes blocks | Always available |
| Typed `-pev` | Appears as soon as the flag is in the chat box | Always available |
| Always-preview | `/pev always on`, then type `//set` or `//replace` without a flag | Off |
| Brush | Hold a brush and aim | On |
| Selection flash | Complete or change a selection | On |

Masks are respected everywhere: `//gmask`, `-m` and brush masks. Masks and patterns that other plugins register in WorldEdit work too, and so do FAWE's own, such as `#linear[...]`. FAWE operations that need `//confirm` are previewed after confirming.

Selection outlines are left to plugins like WorldEditCUI and WorldEditDisplay, this one draws no lines.

### How long a preview stays

| Command | Preview stays |
|---|---|
| `//set stone -pev` | 5 seconds (`dry-run-timeout`) |
| `//set stone -pev 30` | 30 seconds |
| `//set stone -pev 0` | Until you clear or apply it |

Changing the selection clears a typed preview at once.

<details>
<summary>Typing previews in detail</summary>

- `//set` and `//replace` update on every keystroke. Other commands (`//walls`, `//stack`, `//smooth` and so on) are dry-run once after typing pauses for 0.6 seconds.
- You can go back and edit arguments in front of an already typed `-pev`, and the preview follows. The client only sends the text up to the cursor, and moving the cursor looks the same as deleting, so the rest of the line is kept until you type. For the same reason, deleting `-pev` does not clear the preview at once. It expires, or press Esc and run `/pev clear`.
- Commands that change the clipboard (`//cut`) or move the selection with `-s` (`//move`, `//stack`, `//paste`) are not dry-run while typing. Press Enter to dry-run them.
- With always-preview on, Enter still runs the command for real. Typing `//replace <mask>` marks the blocks in lime glass, and once you type the pattern it becomes a real block preview.
- The two stages can be switched separately with `/pev live mask` and `/pev live pattern`. With only the mask stage on, typing `//replace stone diamond_block` keeps showing which blocks will be replaced. Typing `-pev` always shows both.

</details>

<details>
<summary>Carving and preview style</summary>

- Carving hides fake blocks along your line of sight and around your body, so a preview never gets in the way of clicking, placing positions or moving around. It is on by default.
- `replace`-like commands and masked edits show the affected blocks as lime glass, everything else shows the resulting blocks. Change it with `/pev style`.

</details>

## Setup

1. Install Paper 1.21.x with Java 21, and WorldEdit 7.4+ or FastAsyncWorldEdit 2.x (either one)
2. Put the jar from the [latest release](https://github.com/twme-ai/EditPreview/releases/latest) into `plugins/`
3. Restart, make a selection and try `//set stone -pev`

## Commands

Everyone can use the previews by default (`editpreview.use`). Settings are stored per player in `plugins/EditPreview/players/<uuid>.yml` right away, so they survive rejoins, restarts and crashes. Settings from older versions are migrated automatically.

| Command | Description |
|---|---|
| `/pev always [on\|off]` | Always-preview, Enter still executes |
| `/pev brush [on\|off]` | Brush aim preview |
| `/pev live <mask\|pattern> [on\|off]` | Typing stages: mask as lime glass, pattern as real blocks |
| `/pev select [on\|off]` | Lime-glass flash of new selections |
| `/pev carve [on\|off]` | Carve the preview around your line of sight and body |
| `/pev style <auto\|blocks\|glass>` | Automatic, always real blocks or always lime glass |
| `/pev apply` | Apply the current dry-run (re-runs the original command) |
| `/pev clear` (`cancel`) | Clear the preview |
| `/pev mask <mask>` | Mark blocks in the selection that match a mask |
| `/pev pattern <pattern>` | Preview the selection with a pattern, with an [Apply //set] button |
| `/pev help` | Help |

## Configuration

```yaml
max-capture: 1000000     # max blocks captured per dry-run (beyond this still nothing is written, just not shown)
max-display: 150000      # max fake blocks sent (beyond this, the blocks nearest to the player are kept)
live-max-volume: 262144  # typing preview pauses above this selection volume (Enter still dry-runs)
brush-max-size: 32       # brushes larger than this are not previewed
dry-run-timeout: 5       # seconds before a dry-run preview disappears (0 = keep until cleared; per command: -pev N)
selection-flash:
  ticks: 60              # flash duration (20 ticks = 1 second)
  max-volume: 262144     # larger selections don't flash
defaults:                # per-player defaults
  always: false
  brush: true
  live-mask: true
  live-pattern: true
  selection-flash: true
  carve: true
```

## Limitations

- A preview runs the command once, so patterns with randomness are re-rolled on [Apply].
- Entity and biome changes are not previewed. `//butcher` and `//remove` are blocked with `-pev`, because entity removal cannot be intercepted.
- Commands that change no blocks are not intercepted: `//undo`, `//redo`, selection, brush, tool and mask settings, and teleports such as `/up` and `/ascend`.
- Typing dry-runs really run the command without writing, so WorldEdit messages appear in chat and half-typed arguments may produce errors.
- WorldEdit and FAWE still print "Operation completed (N)" or "history: N changed" during a dry-run. Those are the command's own counters, neither the world nor the history changed.
- Fake blocks may turn back into real ones on the client when clicked or when chunks reload. `/pev clear` restores them.

## How it works

```mermaid
flowchart LR
    A["//set stone -pev"] --> B[Flag is removed,<br>command runs in capture mode]
    B --> C{WorldEdit<br>or FAWE?}
    C -- WorldEdit --> D[CaptureExtent<br>records the writes]
    C -- FAWE --> E[IBatchProcessor<br>empties each batch]
    D --> F[Fake blocks for<br>this player only]
    E --> F
    F -- Apply --> G[Original command<br>runs without the flag]
```

<details>
<summary>The parts in detail</summary>

- **WorldEdit**: at the `BEFORE_HISTORY` stage of `EditSessionEvent` a `CaptureExtent` records writes and does not pass them on. Reads return the recorded result first, so later steps of the same command see earlier changes. The mask is taken from the underlying `MaskingExtent`.
- **FAWE**: at `BEFORE_CHANGE` the queue is located and an `IBatchProcessor` (scope `CUSTOM`: after masks, before history) records each chunk's writes and then empties the batch, so neither the world nor history changes. Falls back to `CaptureExtent` if no queue is found.
- **Trigger**: `PlayerCommandPreprocessEvent` detects `-pev` / `--pev`, strips the flag and lets the command run in capture mode.
- **Typing**: the client requests completions on every keystroke. `AsyncTabCompleteEvent` provides the current chat buffer, and after a 250 ms pause it is evaluated on the selection with WorldEdit's mask and pattern parsers.
- **Brush**: follows `BrushTool` (aim, size, material, mask) with its own EditSession calling `brush.build`, with all writes intercepted.
- **Selection flash**: the player's selection is polled every 4 ticks. When it changes to a complete region, only its exposed blocks are sent as lime glass.
- **Display**: previews are `sendMultiBlockChange` fake blocks, fully enclosed blocks are not sent. Carving recomputes every 2 ticks which fake blocks lie in a tube along the line of sight (up to the first real block hit) or in a column around the player, and sends only the difference.

</details>

## Building and testing

```sh
./gradlew build           # build/libs/EditPreview-<version>.jar (also runs the unit tests)
scripts/restart.sh        # deploy to the test server and restart server + client
scripts/e2e.sh            # end-to-end tests (FAWE 2.16.1: 70 checks; WorldEdit 7.4.6: 67, FAWE-only checks skipped)
scripts/persist.sh        # settings survive a server crash (kill -9)
```

The test scripts need a local Paper test server, a Minecraft client, Xvfb and xdotool. The paths are in `scripts/env.sh`.

<div align="center"><sub>

[Releases](https://github.com/twme-ai/EditPreview/releases) | [MIT](LICENSE) © TWME-TW

</sub></div>
