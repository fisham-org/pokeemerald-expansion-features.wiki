This guide documents the time management system that lets the player wind the in-game clock forward to a chosen time of day - from a sign, an NPC, or anything else a script can hang off.

Credits: [fisham33](https://github.com/fisham33)

Built against pokeemerald-expansion 1.17.1.

Note that this feature was primarily built & documented here via AI. It has been manually reviewed & tested but inevitably the documentation will smell like Claude.

---
## Installation
Either pull this branch directly:
```bash
  git pull https://github.com/fisham-org/pokeemerald-expansion-features.git refs/heads/feature/time-manipulation
```

Or add this repo as a remote, pull the branch, then (optionally) delete the remote:
```bash
  git remote add fisham-org https://github.com/fisham-org/pokeemerald-expansion-features
  git pull fisham-org feature/time-manipulation
```

> **Read the ROM Impact section before pulling this into a hack that is already in players' hands.** Turning on `OW_USE_FAKE_RTC` grows `struct SaveBlock3` from 4 bytes to 16 and existing saves will not be compatible.

---

## Overview

pokeemerald-expansion's fake RTC (`OW_USE_FAKE_RTC`) already decouples game time from hardware time and can run it faster than real time. What it does not give you is any way for the *player* to act on that. A night-only encounter is still unreachable at 2pm; the player can only wait it out.

This branch makes the decoupling useful in two steps: run the clock fast so every band comes round within one play session, and let the player skip deliberately to any band from a rest spot.

Everything new lives in one new module (`src/time_skip.c` / `include/time_skip.h`) and one new script file (`data/scripts/time_skip.inc`). Upstream files are touched only to register the two macros, include the script file, and fix two pre-existing bugs that this feature makes visible. `include/constants/rtc.h` and `src/fake_rtc.c` are **not** modified - the config values used are all stock, so there is nothing custom to carry through an expansion merge.

---

### Features

- `settimeofday TIME_MORNING|TIME_DAY|TIME_EVENING|TIME_NIGHT` script command that winds the clock forward and re-tints the map on the same frame
- Never winds backwards - a target already passed today lands on it **tomorrow**, which rolls `VAR_DAYS` and fires the daily events, so resting until morning behaves like a night's sleep (berries grow, daily flags clear, shoal item resets)
- Skip targets land *inside* their band rather than on its boundary, so the screen comes back showing the tint the band is named for
- A ready-made `EventScript_RestSpot` multichoice menu (Until morning / midday / evening / night, B to cancel) that any `bg_event` sign can point at
- `keeptextabovefade` - keeps a message box readable over a hardware fade to black, so "You rested until night." can be shown on the dark screen
- Accelerated clock via the stock `OW_ALTERED_TIME_RATIO`
- A working pause/resume: `OW_FLAG_PAUSE_TIME` is assigned a real flag
- Debug menu wiring for all of it
- `test/time_skip.c` - 11 tests over the clock arithmetic and band tiling

---

## Usage

### Configuration

`include/config/overworld.h`:

```c
#define OW_TIMES_OF_DAY                 GEN_9              // was GEN_LATEST
#define OW_USE_FAKE_RTC                 TRUE               // was FALSE
#define OW_ALTERED_TIME_RATIO           GEN_9              // was GEN_LATEST

#define OW_FLAG_PAUSE_TIME              FLAG_UNUSED_0x020  // was 0
```

`OW_FLAG_PAUSE_TIME` ships as `0`, and `GetFlagPointer()` returns `NULL` for flag 0 - so `pausefakertc` and `resumefakertc` are **silent no-ops** out of the box, and `FakeRtc_ForwardTimeTo()` is not actually atomic while it runs. Assign it a real flag. Any free one will do; pointing it at a stock `FLAG_UNUSED_*` entry keeps `include/constants/flags.h` untouched.

`GEN_LATEST` currently resolves to `GEN_9`, so pinning `OW_TIMES_OF_DAY` is not a behaviour change. It stops the bands shifting under your hack if a future expansion release bumps `GEN_LATEST`, which would silently move every skip target off its band.

### Bands and rate

With `OW_TIMES_OF_DAY >= GEN_8` (`include/constants/rtc.h`):

| Band | Hours | Length | Real time at 20x |
| --- | --- | --- | --- |
| Morning | 06:00-10:00 | 4h | 12 min |
| Day | 10:00-19:00 | 9h | 27 min |
| Evening | 19:00-20:00 | 1h | **3 min** |
| Night | 20:00-06:00 | 10h | 30 min |

`OW_ALTERED_TIME_RATIO` is in-game seconds per real second:

| Value | 1 real hour | Full day | Tint reblend interval |
| --- | --- | --- | --- |
| `GEN_8_PLA` (60) | 60 in-game h | 24 real min | 1 real sec |
| `GEN_9` (20) | 20 in-game h | 72 real min | 3 real sec |
| `TIME_DEBUG` (1) | 1 in-game h | 24 real h | 60 real sec |

`FakeRtc_TickTimeForward()` advances the clock once per 60 frames, and `gTimeUpdateCounter` in `OverworldBasic()` is `SECONDS_PER_MINUTE * 60 / ratio` - 180 frames at 20x - so the tint reblends every in-game minute and steps smoothly rather than visibly jumping.

Note that **evening is a three-minute sliver at 20x**. That is a consequence of keeping the config stock: the `>= GEN_8` band is only one hour wide. If evening needs to be a real part of the day, widen `EVENING_HOUR_BEGIN`/`END` and retune the evening skip target (see Limitations).

### The script command

```
settimeofday TIME_MORNING | TIME_DAY | TIME_EVENING | TIME_NIGHT
```

Winds the clock forward to that band and rebuilds the day/night tint on the same frame. Pair it with `fadescreenswapbuffers`, **not** `fadescreen` (see *What Changed and Why*):

```
MyMap_EventScript_Innkeeper::
	lock
	faceplayer
	msgbox MyMap_Text_SleepTillMorning, MSGBOX_YESNO
	goto_if_eq VAR_RESULT, NO, MyMap_EventScript_Decline
	closemessage
	fadescreenswapbuffers FADE_TO_BLACK
	settimeofday TIME_MORNING
	delay 30
	fadescreenswapbuffers FADE_FROM_BLACK
	release
	end
```

`keeptextabovefade` takes no arguments and is only needed if you want a message box readable while the screen is faded to black.

### Adding a rest spot to a map

Rest spots are `bg_events` (i.e. signposts), not object events - but you can use an object/NPC easily too. A demo is included in Petalburg's Pokémon Center, where a bg_event has been added to the map.

---

## What Changed and Why

### New: `include/time_skip.h` / `src/time_skip.c`

The whole feature, about 100 lines.

| Symbol | Role |
| --- | --- |
| `sSkipTargets[]` | The four targets, as hour + minute |
| `TimeSkip_ToTimeOfDay()` | Winds the clock forward and refreshes the tint |
| `RefreshTimeOfDayPalettes()` | `UpdateTimeOfDay(TRUE)` + `FormChangeTimeUpdate()` + `ApplyWeatherColorMapIfIdle()` |
| `TimeSkip_GetTargetHour/Minute()` | Test hooks onto `sSkipTargets` |
| `ScrCmd_settimeofday()` | The script command |
| `Script_KeepTextAboveFade()` | The `keeptextabovefade` command |

```c
void TimeSkip_ToTimeOfDay(enum TimeOfDay timeOfDay)
{
    const struct SkipTarget *target;

    if (!OW_USE_FAKE_RTC)
        return;

    if (timeOfDay >= TIMES_OF_DAY_COUNT)
        timeOfDay = TIME_MORNING;

    target = &sSkipTargets[timeOfDay];
    FakeRtc_ForwardTimeTo(target->hour, target->minute, 0);
    RefreshTimeOfDayPalettes();
}
```

`OverworldBasic()`'s periodic refresh is up to a full in-game minute away - several real seconds - so the tint has to be rebuilt on **this** frame, while the screen is still black, or the player watches it snap after the fade in.

### Skip targets sit inside their band, not on the boundary

`UpdateTimeOfDay()` blends between two bands' tints, weighted across the band, and weight 256 means *fully the starting colour*. Landing on `MORNING_HOUR_BEGIN` therefore renders at **full night tint** while `gTimeOfDay` already reads `TIME_MORNING` - technically morning, visually midnight.

```c
static const struct SkipTarget sSkipTargets[TIMES_OF_DAY_COUNT] =
{
    [TIME_MORNING] = { MORNING_HOUR_BEGIN + ((MORNING_HOUR_END - MORNING_HOUR_BEGIN) / 2), 0 },
    [TIME_DAY]     = { 12,  0 },
    [TIME_EVENING] = { 19, 30 },
    [TIME_NIGHT]   = { 21,  0 },
};
```

| Skip to | Time | Blend on arrival | Why |
| --- | --- | --- | --- |
| Morning | 08:00 | full morning | band midpoint, peak morning tint |
| Day | 12:00 | flat, no tint | comfortably inside 10:00-19:00 |
| Evening | 19:30 | 50% day / 50% evening | the only real sunset available |
| Night | 21:00 | full night | past the evening→night blend |

**Evening needs the half hour.** The band is 19:00-20:00, so both whole-hour boundaries are useless: 19:00 still renders at weight 256 - fully the *day* colour - and 20:00 has already crossed into `TIME_NIGHT`. 19:30 is the only point that both reads as `TIME_EVENING` and looks like dusk.

Morning is derived from the band constants so it tracks the band if it moves; the other three are literals tuned to the `>= GEN_8` bands. **If you change `OW_TIMES_OF_DAY`, retune them.**

### New: `data/scripts/time_skip.inc`

`EventScript_RestSpot` - a `dynmultipush`/`dynmultistack` menu with the four bands, cancellable with B. Registered by one line in `data/event_scripts.s`:

```
	.include "data/scripts/time_skip.inc"
```

The sequence per option is: buffer the band name → `settimeofday` → fade out → hold → message on the dark screen → fade back in. The clock moves **before** the fade, so the tint is already correct when the screen returns.

```
EventScript_RestCommon::
	closemessage
	fadescreenswapbuffers FADE_TO_BLACK
	delay 30
	keeptextabovefade
	msgbox Text_Rested, MSGBOX_DEFAULT
	closemessage
	delay 20
	fadescreenswapbuffers FADE_FROM_BLACK
	releaseall
	end
```

### New macros (`asm/macros/event.inc`)

```
	.macro settimeofday timeOfDay:req
	callnative ScrCmd_settimeofday, requests_effects=1
	.4byte \timeOfDay
	.endm

	.macro keeptextabovefade
	callnative Script_KeepTextAboveFade, requests_effects=1
	.endm
```

### Use `fadescreenswapbuffers`, not `fadescreen`

`fadescreen` copies `gPlttBufferFaded` over `gPlttBufferUnfaded` on the way out, so the "unfaded" buffer it will fade *back* to is now black. That is fine when you transition to a different screen and something rebuilds it, and broken when you fade back in on the same map. The warning comment in `FadeSelectedPals()` (`src/field_weather.c`, which `FadeScreen()` wraps) names `fadescreenswapbuffers` as the alternative.

`fadescreenswapbuffers` uses `FadeScreenHardware()` (BLDCNT/BLDY) and leaves the palette buffers alone. That is also why `settimeofday` has to refresh the tint itself.

### Bundled bug fixes

Both are pre-existing upstream bugs, still present in 1.17.1. Neither is caused by this feature, but both become visible once time moves 20x and a rest spot can reach night instantly.

**1. Daily events never fire on a fresh save if your intro isn't Littleroot.** `FLAG_SYS_CLOCK_SET` is only ever set by `ReturnFromStartWallClock()` (`src/clock.c`), reached via `special StartWallClock` in the Littleroot bedroom. A hack with a custom intro never runs it, so `DoTimeBasedEvents()` never fires - no berry growth, no daily rollover, ever. Fixed by calling `InitTimeBasedEvents()` in `CB2_NewGame()` alongside the existing `RtcCalcLocalTimeOffset(0, 10, 0, 0)`.

**2. Night music lookup reads out of bounds.** `GetNightMusicFromTrack()` (`src/overworld.c`) indexes `sNightMusicTable[track - START_MUS]` with no lower bound. A map carrying `MUS_DUMMY` (0) against `START_MUS` 350 gives index **-350** and returns whatever garbage sits there as a track id. Guarded:

```c
    if (track < START_MUS || track >= END_MUS)
        return track;
```

If you take this fix, also grep your maps for `"music": "MUS_DUMMY"` and set them to a real track - the guard stops the crash, not the silence.

---

## Files Modified

| File | Change |
| --- | --- |
| `src/time_skip.c` | The feature (new file) |
| `include/time_skip.h` | Declarations (new file) |
| `data/scripts/time_skip.inc` | `EventScript_RestSpot` menu and text (new file) |
| `test/time_skip.c` | 11 tests (new file) |
| `asm/macros/event.inc` | `settimeofday` + `keeptextabovefade` macros |
| `data/event_scripts.s` | `.include` for `time_skip.inc` |
| `include/config/overworld.h` | Fake RTC on, bands and rate pinned to `GEN_9`, `OW_FLAG_PAUSE_TIME` assigned a real flag |
| `src/overworld.c` | Night music out-of-range guard, `InitTimeBasedEvents()` in `CB2_NewGame()`, test hook |
| `include/overworld.h` | `Test_GetNightMusicFromTrack()` declaration |
| `src/debug.c` | Debug menu labels |
| `data/scripts/debug.inc` | Debug script bodies |
| `data/maps/PetalburgCity_PokemonCenter_1F/map.json` | Four rest-spot signs on the 2x2 table (demo) |
| `test/save.c` | `T_SAVEBLOCK3_SIZE` 4 → 16 (see ROM Impact) |

---

## Testing

### Automated

```bash
make check TESTS="test/time_skip.c"   # 11 tests, all passing
make check TESTS="test/save.c"        # needs T_SAVEBLOCK3_SIZE bumped to 16
```

| Test | What it pins down |
| --- | --- |
| Every hour reports exactly one time of day | all 24 hours, parametrized |
| Bands tile the whole day with no gap | every band owns >=1 hour, total is 24 |
| Each skip target lands inside the band it names | the boundary trap |
| `settimeofday` reaches every band from every band | all 16 from→to pairs |
| A skip never winds the clock backwards | starts 1h past the target |
| Skipping to a time already passed rolls over | day counter increments |
| The `settimeofday` script command moves the clock | the scrcmd, via `RUN_OVERWORLD_SCRIPT` |
| Pausing the fake RTC stops the clock | the `OW_FLAG_PAUSE_TIME` fix |
| One tick advances by the configured ratio | the 20x rate |
| Night music lookup passes through an out-of-table track | the `MUS_DUMMY` fix |
| Night music lookup is a no-op outside of night | no false positives |

The bands are read from the `*_HOUR_*` constants rather than hardcoded, so the suite keeps working if the bands are retuned. Two test hooks were added, following the existing `Test_GetPartyMenuFieldMoves` pattern: `Test_GetNightMusicFromTrack()` in `src/overworld.c` exposes the static lookup, and `TimeSkip_GetTargetHour()` / `TimeSkip_GetTargetMinute()` expose the skip table.

### Debug menu

Wired into the **Scripts** submenu (`src/debug.c` labels, `data/scripts/debug.inc` bodies). Feel free to remove these if not relevant.

| Slot | Does |
| --- | --- |
| Rest menu | Opens `EventScript_RestSpot` anywhere - no walk to a Center |
| -> Morning / Day / Evening / Night | Skips behind the real fade, then reports |
| Show clock | Time + band, without changing anything |
| Pause/resume clock | Toggles `OW_FLAG_PAUSE_TIME`, reports the state |

Leave **Show clock** open and watch the minutes to confirm the rate - one in-game minute per 3 real seconds at 20x.

### Manual test scases

Everything visual has to be checked by hand:

- "You rested until X." is actually readable
- The fade out / hold / message / fade in sequence paces well
- Each option arrives on the right tint, and "Until evening" (19:30) looks like dusk rather than midday
- Tint steps smoothly as time passes, not in visible jumps
- Rest signs sit on tiles the player can reach and face
- Night music on every map, especially any still carrying `MUS_DUMMY`
- New game starts at 10:00, and berries grow / daily flags clear afterwards

---

## ROM Impact

- **Save data: not backwards compatible.** `struct SaveBlock3` carries a `struct SiiRtcInfo fakeRTC` under `OW_USE_FAKE_RTC`, taking it from 4 bytes to 16. `test/save.c` catches this deliberately - it fails with `EXPECT_EQ(16, 4)` until you update `T_SAVEBLOCK3_SIZE`, which is what its header comment tells you to do. This is the thing to think hardest about if your hack is already in players' hands.
- **Skipping inside a Pokémon Center defers the daily rollover.** `DoTimeBasedEvents()` skips while `InPokemonCenter()`, so resting past midnight rolls the day over when the player steps outside. `UpdatePerDay()` diffs `VAR_DAYS`, so nothing is lost - it just happens a few steps later.
- **One flag consumed.** `OW_FLAG_PAUSE_TIME` needs a real flag.

---

## Limitations

- **Evening is a three-minute sliver at 20x.** The `>= GEN_8` evening band is one hour wide. Widening `EVENING_HOUR_BEGIN`/`END` fixes it, but note that a custom sentinel's `#if` branch must come **first** in `constants/rtc.h`'s chain - a value like `GEN_COUNT + 4` also satisfies `>= GEN_8` and would silently fall into the Gen 8 branch.
- **Assumes a four-band config.** `GEN_2`/`GEN_3`/`GEN_4` collapse morning and/or evening to zero hours, and the skip menu has nothing sensible to point at. Change `OW_TIMES_OF_DAY` and the three literal skip targets have to be retuned by hand.
- **The game still starts at a fixed 10:00.** Seeding the fake RTC from the real hardware clock was deliberately not attempted: `RtcInit()` returns early under `OW_USE_FAKE_RTC` so the SII RTC is never probed; `ConvertBcdToBinary()` short-circuits and returns its argument raw under the same config, so BCD decoding has to be done locally; and if `SIIRTCINFO_24HOUR` is clear the hour field carries a PM bit and needs rejecting with a fallback.
- **`OW_TIME_OF_DAY_ENCOUNTERS` is left `FALSE`.** Only tints, form changes, night music and script checks respond to time. Flip it when you have per-band encounter tables - and note `OW_TIME_OF_DAY_FALLBACK` defaults to `TIME_MORNING`.
- **The clock only ever goes forward.** There is no "set the time to X" command; a target already passed today lands on it tomorrow. That is the intended behaviour for resting, but it means `settimeofday` cannot be used to pin a cutscene to a particular hour without rolling the day.
- **Nothing gates the skip.** No cost, no cooldown, no flag check - if a script can run, it can skip. Add your own gating if time is meant to be a resource.
- **Rest spot placement is manual.** Signs must sit on the furniture tile the player faces, and collision lives in a packed binary that is invisible to reading `map.json`, so placement has to be verified against the rendered map rather than trusted.

---

## Credits

**Implementation:** [fisham33](https://github.com/fisham33)