# Extended Options Menu (Battle Mode, Battle Speed, Autorun, Followers)

This guide documents an extended options menu: a second page in the Options menu, navigated with L/R, holding four new settings - Followers, Battle Mode, Battle Speed and Autorun. Each one is individually toggleable at compile time, and the whole second page can be compiled out.

Credits:
- [fisham33](https://github.com/fisham33): this feature branch
- [The Pit](https://github.com/TeamAquasHideout/pokeemerald/tree/thepit_v2) & [Pokabbie](https://github.com/pokabbie) (Emerald Rogue): most of the design & code for battle speed

Built against pokeemerald-expansion 1.17.1.

Note that this feature was primarily built & documented here via AI. It has been manually reviewed & tested but inevitably the documentation will smell like Claude.

---
## Installation
Either pull this branch directly:
```bash
  git pull https://github.com/fisham-org/pokeemerald-expansion-features.git refs/heads/feature/battle-mode-toggle
```

Or add this repo as a remote, pull the branch, then (optionally) delete the remote:
```bash
  git remote add fisham-org https://github.com/fisham-org/pokeemerald-expansion-features
  git pull fisham-org feature/battle-mode-toggle
```

---

## Overview

The vanilla Options menu is a single fixed screen with no room to grow. This branch turns it into a paged menu and adds four settings on page 2:

- **Followers** - show or hide overworld follower Pokémon
- **Battle Mode** - force every trainer battle to singles (1v1) or doubles (2v2), or leave the original format alone (MIX)
- **Battle Speed** - run battles at 1x, 2x, 3x or 4x
- **Autorun** - always run, without holding B

Everything is driven by `OPT_*` config defines, so you can take the paged menu and only the options you want - or set the master toggle to FALSE and keep the vanilla single-page menu with all of the new code compiled out.

(old video which doesn't show battle speed/autorun):
https://github.com/user-attachments/assets/aab00117-76d9-452c-833f-53b02d117e46

---

### Features

- Two-page options menu with L/R navigation and page indicator dots in the header
- Settings are saved on every page change as well as on exit, so nothing is lost when flipping pages
- The menu reopens on the page you last used
- **Battle Mode**: 1v1 / 2v2 / MIX, applied to ordinary trainer battles, script-declared double battles and rematches, respecting `trainers.party` configuration in MIX mode
- Safety checks prevent invalid doubles battles in every mode (trainer has one Pokémon, or the player has fewer than two usable Pokémon)
- **Battle Speed**: 1X / 2X / 3X / 4X, accelerating the whole battle update loop, with automatic slowdowns where speed would hurt (move selection, palette fades, catching, Battle Scene OFF) and an L-button hold to force 1x at any time
- **Autorun**: ON / OFF, reusing the existing running shoes rules
- **Followers**: SHOW / HIDE, backed by a flag so scripts can read it too
- Defaults are all vanilla behaviour: MIX, 1X, autorun OFF
- Automated tests for the battle mode logic

---

## Configuration

All config defines live in `include/config/general.h`:

```c
// Master toggle: enables page 2 + L/R navigation
#define OPT_EXTENDED_OPTIONS_MENU    TRUE

// Individual option toggles (only active when master is TRUE)
#define OPT_FOLLOWERS                TRUE    // Show/hide follower Pokémon toggle
#define OPT_BATTLE_MODE              TRUE    // Battle mode (1v1 / 2v2 / Mix) toggle
#define OPT_BATTLE_SPEED             TRUE    // Battle speed (1x-4x) toggle
#define OPT_AUTORUN                  TRUE    // Autorun (always sprint) toggle
```

- `OPT_EXTENDED_OPTIONS_MENU = FALSE` gives you the vanilla single-page menu. All page 2 code is compiled out and L/R do nothing.
- Each individual toggle guards both its menu entry and its runtime logic - `OPT_AUTORUN = FALSE` also compiles out the autorun check in `field_player_avatar.c`.
- The page 2 enum auto-increments, so the menu lays out correctly whichever combination you pick. All combinations build.

**If you want the Followers option**, note that it drives `FLAG_POKEMON_FOLLOWERS` (`0x21`, repurposed from `FLAG_UNUSED_0x021`), which the branch wires into `include/config/overworld.h` as `B_FLAG_FOLLOWERS_DISABLED`. The branch also sets `OW_FOLLOWERS_ENABLED` to TRUE. If your project doesn't use follower Pokémon, set `OPT_FOLLOWERS = FALSE` and revert those two `overworld.h` values.

---

## What Changed and Why

### Constants & Data Structure

1. **New battle mode constants** (`include/constants/battle_mode.h` - new file):
   - `BATTLE_MODE_SINGLES` (0), `BATTLE_MODE_DOUBLES` (1), `BATTLE_MODE_MIXED` (2, default)

2. **Battle speed constants** (`include/constants/global.h`):
   - `OPTIONS_BATTLE_SPEED_1X` (0) through `OPTIONS_BATTLE_SPEED_4X` (3)

3. **SaveBlock2 changes** (`include/global.h`):
   - `battleMode:2`, `optionsBattleSpeed:2`, `optionsAutoRun:1`
   - 5 bits taken from existing padding, one padding bit left, no save size increase

4. **Follower flag** (`include/constants/flags.h`, `include/config/overworld.h`):
   - `FLAG_POKEMON_FOLLOWERS` (`0x21`), used as `B_FLAG_FOLLOWERS_DISABLED`

5. **Battle struct** (`include/battle.h`):
   - `hasBattleInputStarted:1` - tracks whether the player has reached move selection yet this battle

6. **String IDs** (`include/strings.h`, `src/strings.c`):
   - The vanilla option-menu strings move out of `option_menu.c` statics into `strings.c` so both pages can share them
   - New: `gText_BattleMode`, `gText_BattleModeSingles/Doubles/Mixed` ("1v1"/"2v2"/"MIX"), `gText_BattleSpeed`, `gText_BattleSpeed1x`-`4x`, `gText_Autorun`, `gText_Follower`, `gText_FollowerShow/Hide`, `gText_SmallDot`, `gText_LargeDot` (`{EMOJI_CIRCLE}`), `gText_PageNav` (`{L_BUTTON}{R_BUTTON} PAGE`)

7. **Config defines** (`include/config/general.h`): the five `OPT_*` toggles above

---

### Core Functionality

**Modified**: `src/battle_setup.c`

One static predicate decides the format of an upcoming trainer battle:

```c
// TRUE when the upcoming trainer battle should run as a double battle, honouring the
// player's battle mode preference. BATTLE_MODE_MIXED keeps whatever the script and the
// trainer's own data asked for. A double battle is downgraded back to a single when the
// trainer only has one Pokemon or the player doesn't have two usable ones, so forcing
// doubles never leaves the player stuck on the "not enough Pokemon" message.
static bool32 ShouldTrainerBattleBeDouble(void)
{
    bool32 isDouble;

    if (gSaveBlock2Ptr->battleMode == BATTLE_MODE_SINGLES)
        return FALSE;
    else if (gSaveBlock2Ptr->battleMode == BATTLE_MODE_DOUBLES)
        isDouble = TRUE;
    else
        isDouble = TRAINER_BATTLE_PARAM.isDoubleBattle
                || GetTrainerBattleType(TRAINER_BATTLE_PARAM.opponentA) == TRAINER_BATTLE_TYPE_DOUBLES;

    return isDouble
        && GetTrainerPartySizeFromId(TRAINER_BATTLE_PARAM.opponentA) != 1
        && GetMonsStateToDoubles_2() == PLAYER_HAS_TWO_USABLE_MONS;
}
```

It is called from three places:

- `TrainerBattleLoadArgs()` writes the result straight back into `TRAINER_BATTLE_PARAM.isDoubleBattle`, so everything downstream of the `trainerbattle` script command sees the resolved format
- `BattleSetup_StartTrainerBattle()` uses it in place of the upstream `GetTrainerBattleType(...) == TRAINER_BATTLE_TYPE_DOUBLES` check that sets `BATTLE_TYPE_DOUBLE`
- `BattleSetup_StartRematchBattle()` does the same for rematches

In MIX mode the predicate returns exactly what upstream would have done, so it is a no-op by design. Special setups (multi-trainer battles, Trainer Hill, Battle Pyramid, tutorial battles) take other branches and are untouched.

`CB2_EndTrainerBattle()` also gained a `!NoAliveMonsForPlayer()` term in its whiteout condition, so a defeat outcome where the player still has a healthy Pokémon (forfeit, draw) returns to the field instead of whiting out.

**Modified**: `src/battle_main.c`, `src/battle_controllers.c`

`BattleMainCB2()` runs the battle update loop N times per frame instead of once:

```c
void BattleMainCB2(void)
{
    u32 speedScale = GetBattleSpeedScale(FALSE);

    if (gBattleResults.caughtMonSpecies)
        speedScale = 1;

    if (speedScale <= 1)
    {
        // Maintain OG order for compat
        AnimateSprites();
        BuildOamBuffer();
        RunTextPrinters();
        UpdatePaletteFade();
        RunTasks();
    }
    else
    {
        // ... N-1 accelerated iterations, then one final full update
    }
    // ...
}
```

The accelerated iterations also call `VBlankCB_Battle()` and `gMain.callback1` - both matter, see Technical Details below - and bail out of the loop the moment `UpdatePaletteFade()` reports `PALETTE_FADE_STATUS_LOADING`.

`GetBattleSpeedScale(bool32 forHealthbar)` (in `battle_controllers.c`) turns the saved setting into that multiplier, applying the L-button override and the move-selection / Battle-Scene-OFF slowdowns. `InBattleChoosingMoves()` and `InBattleRunningActions()` are small helpers in `battle_main.c` that compare `gBattleMainFunc` against `HandleTurnActionSelectionState` and `RunTurnActionsFunctions`.

**Modified**: `src/field_player_avatar.c`

Autorun is a single condition in `PlayerNotOnBikeMoving()`:

```c
    if (!(gPlayerAvatar.flags & PLAYER_AVATAR_FLAG_UNDERWATER)
#if OPT_AUTORUN == TRUE
     && ((heldKeys & B_BUTTON) || gSaveBlock2Ptr->optionsAutoRun)  // B button OR autorun
#else
     && (heldKeys & B_BUTTON)
#endif
     && FlagGet(FLAG_SYS_B_DASH)
```

Every other running restriction (underwater, metatile behaviour, follower NPCs coming through doors) is untouched, so autorun can never run somewhere holding B couldn't.

**Modified**: `src/new_game.c`

`SetDefaultOptions()` initialises `battleMode = BATTLE_MODE_MIXED` (unguarded), `optionsBattleSpeed = OPTIONS_BATTLE_SPEED_1X` (guarded by `OPT_BATTLE_SPEED`) and `optionsAutoRun = FALSE` (guarded by `OPT_AUTORUN`).

---

### Options Menu

**Modified**: `src/option_menu.c`

**Page 1 (classic options)** - always present: Text Speed, Battle Scene, Battle Style, Sound, Button Mode, Frame Type, Cancel.

**Page 2 (extended options)** - guarded by `OPT_EXTENDED_OPTIONS_MENU`: Followers, Battle Mode, Battle Speed, Autorun, Cancel, each additionally guarded by its own toggle.

Key functions, all conditionally compiled:

- `Task_OptionMenuFadeIn_Pg2()` / `Task_OptionMenuProcessInput_Pg2()` - page 2 task handlers
- `Process_ChangePage()` / `Task_ChangePage()` - L/R page navigation
- `DrawOptionsPg1()` / `DrawOptionsPg2()` - per-page draw entry points
- `BattleMode_ProcessInput()` / `BattleMode_DrawChoices()` - 1v1 / 2v2 / MIX
- `BattleSpeed_ProcessInput()` / `BattleSpeed_DrawChoices()` - 1X / 2X / 3X / 4X
- `Autorun_ProcessInput()` / `Autorun_DrawChoices()` - ON / OFF
- `Follower_ProcessInput()` / `Follower_DrawChoices()` - SHOW / HIDE
- `ReadAllCurrentSettings()` / `SaveCurrentSettings()` - load and store every option; `SaveCurrentSettings()` is called on page change as well as on exit
- `DrawTextOption()` - replaces `DrawHeaderText()`, drawing "OPTION", the page dots and the L/R hint

Every page 2 construct - enum entries, Y positions, task data macros, forward declarations, name arrays and function bodies - sits behind `#if OPT_EXTENDED_OPTIONS_MENU == TRUE && OPT_<FEATURE> == TRUE`, so no configuration produces unused-code warnings or build errors.

---

## Technical Details

### Battle Mode Resolution

1. `BATTLE_MODE_SINGLES` short-circuits to FALSE - nothing can force a double battle
2. `BATTLE_MODE_DOUBLES` starts from TRUE; `BATTLE_MODE_MIXED` starts from whatever the script asked for (`TRAINER_BATTLE_PARAM.isDoubleBattle`, i.e. `trainerbattle_double`) or the trainer's own data (`TRAINER_BATTLE_TYPE_DOUBLES`)
3. Both safety checks then apply to *every* mode

Because the answer is written back into `TRAINER_BATTLE_PARAM.isDoubleBattle` at load time, script-declared doubles and trainer-data doubles converge on one source of truth, and the trainer's intro and defeat text still run normally after a conversion in either direction.

### Safety Checks

**Trainer party size** - `GetTrainerPartySizeFromId(TRAINER_BATTLE_PARAM.opponentA) != 1`. A trainer with a single Pokémon can't fill both opposing slots, so the battle stays a single.

**Player usable Pokémon** - `GetMonsStateToDoubles_2() == PLAYER_HAS_TWO_USABLE_MONS`. Without two healthy Pokémon the player would be stuck on the "not enough Pokémon" message, so the battle stays a single. This also protects an ordinary `trainerbattle_double` in MIX mode.

### Battle Speed - How It Works

Battle speed accelerates the *entire battle update loop*, not just animations: each frame, the battle logic runs several times before the frame is presented.

Both `RunTasks()` and `VBlankCB_Battle()` have to run on every accelerated iteration. `RunTasks()` advances the battle state machine; `VBlankCB_Battle()` updates the battle backgrounds. Run only one of them and sprites and backgrounds desync.

Safeguards:

| Safeguard | Trigger | Where | Why |
|---|---|---|---|
| L-button override | `JOY_HELD(L_BUTTON)` | `GetBattleSpeedScale` | Let the player slow things down on demand |
| Move selection | `InBattleChoosingMoves()` | `GetBattleSpeedScale` | UI responsiveness while taking input |
| Battle Scene OFF | `optionsBattleSceneOff && InBattleRunningActions()` | `GetBattleSpeedScale` | Text stays readable when there are no animations to watch |
| Pokémon catching | `gBattleResults.caughtMonSpecies` | `BattleMainCB2` | Keep the catching sequence dramatic |
| Palette fade | `PALETTE_FADE_STATUS_LOADING` | `BattleMainCB2` speed loop | Fading while the loop repeats corrupts blending |

The `hasBattleInputStarted` flag means the move-selection and Battle-Scene-OFF slowdowns only apply once the player has reached move selection for the first time - so the battle intro still plays at the configured speed.

### Followers

The Followers option is the one page 2 entry not backed by SaveBlock2: it reads and writes `FLAG_POKEMON_FOLLOWERS` directly. Since `B_FLAG_FOLLOWERS_DISABLED` points at the same flag, SET means followers are hidden (HIDE) and CLEAR means they're shown (SHOW), and any script can read or change the same flag.

### Save Data Layout

```c
struct SaveBlock2 {
    // ... at offset 0x14
    u16 optionsTextSpeed:3;
    u16 optionsWindowFrameType:5;
    u16 optionsSound:1;
    u16 optionsBattleStyle:1;
    u16 optionsBattleSceneOff:1;
    u16 regionMapZoom:1;
    u16 battleMode:2;           // 0=Singles, 1=Doubles, 2=Mixed
    u16 optionsBattleSpeed:2;   // 0=1x, 1=2x, 2=3x, 3=4x
    u16 optionsAutoRun:1;       // 0=OFF, 1=ON
    //u16 padding1:1;
    // ...
};
```

### Config Guard Architecture

```
OPT_EXTENDED_OPTIONS_MENU (master)
├── Controls: PAGE_COUNT, page 2 task functions, L/R navigation,
│             page 2 enum, menu name array, DrawOptionsPg2,
│             Process_ChangePage, Task_ChangePage
│
├── OPT_FOLLOWERS      → MENUITEM_FOLLOWER, Follower_ProcessInput/DrawChoices,
│                        tFollower read/save, FLAG_POKEMON_FOLLOWERS set/clear
├── OPT_BATTLE_MODE    → MENUITEM_BATTLEMODE, BattleMode_ProcessInput/DrawChoices,
│                        tBattleMode read/save
├── OPT_BATTLE_SPEED   → MENUITEM_BATTLESPEED, BattleSpeed_ProcessInput/DrawChoices,
│                        tBattleSpeed read/save, new_game.c default
└── OPT_AUTORUN        → MENUITEM_AUTORUN, Autorun_ProcessInput/DrawChoices,
                         tAutorun read/save, field_player_avatar.c check,
                         new_game.c default
```

Neither the battle speed runtime logic nor `ShouldTrainerBattleBeDouble()` is guarded by config. Both read save fields that default to vanilla behaviour (1x, MIX), so they are no-ops when their menu entry is compiled out - which keeps the preprocessor out of performance-critical battle code.

---

## Extending the Options Menu

To add your own option to page 2:

1. Add an `OPT_YOUR_FEATURE` define to `include/config/general.h`
2. Add `MENUITEM_YOUR_FEATURE` to the page 2 enum, inside `#if OPT_YOUR_FEATURE == TRUE`
3. Add the Y position, task data macro, menu name entry and forward declarations, each behind `#if OPT_EXTENDED_OPTIONS_MENU == TRUE && OPT_YOUR_FEATURE == TRUE`
4. Add it to `DrawOptionsPg2()`, `ReadAllCurrentSettings()`, `SaveCurrentSettings()` and `Task_OptionMenuProcessInput_Pg2()`, with matching guards
5. Implement `YourFeature_ProcessInput()` and `YourFeature_DrawChoices()`

The enum auto-increment handles layout for you. Task data slots are assigned explicitly (`tFollower` = `data[7]` through `tAutorun` = `data[10]`), so a new option takes `data[11]`.

Adding a fourth **battle mode** instead is a matter of defining the constant in `include/constants/battle_mode.h`, adding its strings, widening `BattleMode_DrawChoices()` and `BattleMode_ProcessInput()`, and adding a branch to `ShouldTrainerBattleBeDouble()`. The 2-bit save field supports four modes in total.

---

## Testing

### Automated

`test/battle_mode.c` covers the battle mode resolution logic:

```bash
make check TESTS="test/battle_mode.c"
```

- **"(Battle mode) battle mode converts trainer battles"** - 18 parametrized cases: each of the three modes against a one-Pokémon trainer, a multi-Pokémon singles trainer and a doubles trainer, with and without a script-requested double
- **"(Battle mode) a double battle requires two usable Pokémon"** - 6 party compositions, asserting both that forced doubles downgrade and that a plain `trainerbattle_double` in MIX mode downgrades too

The tests drive `TrainerBattleLoadArgs()` directly and read back `TRAINER_BATTLE_PARAM.isDoubleBattle`. They address trainers by numeric id from `test/battle/trainer_control.h`, because test builds exclude the real trainer table; the `ASSUMPTIONS` block fails loudly if upstream ever reshapes those trainers.

Battle speed, autorun, follower visibility and the menu itself have no automated coverage - they are UI and field behaviour.

### Manual test cases

**Configuration**
- All toggles TRUE: every option appears on page 2
- Master FALSE: vanilla single-page menu, L/R do nothing
- All individual toggles FALSE: page 2 shows only Cancel
- Arbitrary mixed combinations build and lay out correctly

**Battle Mode**
- 1v1: all trainer battles are singles, including scripted `trainerbattle_double` fights and doubles-flagged trainers
- 2v2: singles trainers become doubles, except where a safety check applies
- MIX: battles match their original design
- Safety: 2v2 against a trainer with one Pokémon stays a single
- Safety: 2v2 with only one healthy party Pokémon stays a single
- Intro and defeat text still play correctly after a conversion in either direction
- Rematches honour the setting

**Battle Speed**
- Each of 1x-4x behaves in battle
- Move and target selection stay responsive (1x)
- Holding L forces 1x
- Palette fades at 4x show no graphical corruption
- Battle Scene OFF at 4x keeps text readable
- Catching a Pokémon at 4x plays the catch sequence at 1x

**Autorun**
- ON runs without holding B; running shoes are still required
- Restrictions still apply (underwater, restricted tiles, follower NPCs)

**General**
- Change a setting, press L/R, back out - the change is kept
- Change settings, save, reload - settings persist
- New game defaults: MIX, 1X, autorun OFF
- Page indicator dots track the current page

---

## Known Limitations

- **Link battles**: battle speed is not disabled in link battles and could cause desyncs. If your project uses link battles, add a `gBattleTypeFlags & BATTLE_TYPE_LINK` check to `GetBattleSpeedScale()`.
- **Real hardware**: 4x speed asks a lot of the GBA CPU in complex battles - I haven't tested on real hardware but I expect that there are impacts here.
- **Existing saves**: the new bitfields come from padding, so saves made before this feature may hold arbitrary values in them. The defaults only apply to new games.
- **FRLG builds**: `FLAG_POKEMON_FOLLOWERS` is only defined in the non-FRLG branch of `flags.h`, so `OPT_FOLLOWERS = TRUE` will not compile for `make firered` / `make leafgreen`.
- **Autorun and doors**: follower NPCs can lag behind when entering doors at running speed.

---

## Credits

- **Battle speed design & code**: Pokabbie (Emerald Rogue) and [The Pit](https://github.com/TeamAquasHideout/pokeemerald/tree/thepit_v2)
- **Other functionality (Battle Mode toggle, autorun/followers)**: [fisham33](https://github.com/fisham33)