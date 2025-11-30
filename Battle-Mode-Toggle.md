# Battle Mode Toggle
This guide documents the Battle Mode setting added to the options menu, allowing players to customize whether trainer battles are singles (1v1), doubles (2v2), or mixed (original).

Credits: [fisham33](https://github.com/fisham33)

---
## Installation
Either pull this branch directly:
```
  git pull https://github.com/fisham-org/pokeemerald-expansion-features.git refs/heads/feature/battle-mode-toggle
```

Or add this repo as a remote, pull the branch, then (optionally) delete the remote:
```
  git remote add fisham-org https://github.com/fisham-org/pokeemerald-expansion-features
  git pull fisham-org feature/battle-mode-toggle
```

---

## Overview

This feature adds a "Battle Mode" setting to the options menu that gives players control over the format of trainer battles. Players can force all trainer battles to be singles, force them to be doubles, or use 'mixed' mode (the existing trainer configuration to determine whether a fight is singles or doubles). The system includes safety checks to prevent doubles battles when the trainer has only one Pokemon or the player doesn't have two usable Pokemon.

https://github.com/user-attachments/assets/aab00117-76d9-452c-833f-53b02d117e46

---

### Features

- Add new 'battle mode' selection to the Options menu for 1v1, 2v2, or MIX
- Multi-page options menu with L/R button navigation
- Automatic conversion of trainer battle types based on preference, respecting trainers.party configuration
- Safety checks prevent invalid doubles battles
- Default setting is MIXED mode for vanilla experience
- Setting persists in save data across sessions

**Core Feature**: Players can select their preferred battle format from the options menu. 1v1 mode converts all trainer battles to singles, 2v2 mode converts all to doubles, and MIXED mode (default) keeps the original battle type as designed.

**Quality-of-Life**: The options menu now has two pages accessible via L/R buttons, allowing for future expansion of settings without cramming everything onto one screen.

---

## What Changed and Why

### Constants & Data Structure

1. **New Battle Mode Constants** (include/constants/battle_mode.h - NEW FILE):
   - BATTLE_MODE_SINGLES (0): Convert all battles to singles
   - BATTLE_MODE_DOUBLES (1): Convert all battles to doubles
   - BATTLE_MODE_MIXED (2): Keep original battle type (default)

2. **SaveBlock2 Changes** (include/global.h):
   - Added `battleMode:2` bitfield (2 bits, supports 4 values)
   - No bytes added to save size (used previously unused padding bits)
   - Initialized to BATTLE_MODE_MIXED in new games

3. **Menu Expansion** (src/option_menu.c):
   - Page 1 items: Text Speed, Battle Scene, Battle Style, Sound, Button Mode, Frame Type
   - Page 2 items: Followers, Battle Mode
   - Added `sCurrPage` static variable to track current page
   - Added task data fields: `tFollower` (data[7]), `tBattleMode` (data[8])

4. **String IDs** (include/strings.h, src/strings.c):
   - gText_BattleMode: "BATTLE MODE"
   - gText_BattleModeSingles: "1v1"
   - gText_BattleModeDoubles: "2v2"
   - gText_BattleModeMixed: "MIX"
   - gText_Follower: "FOLLOWERS"
   - gText_FollowerShow/gText_FollowerHide: "SHOW"/"HIDE"
   - gText_SmallDot: "·" (for page indicators)
   - gText_LargeDot: "{EMOJI_CIRCLE}" (for current page indicator)
   - gText_PageNav: "{L_BUTTON}{R_BUTTON} PAGE"

---

### Core Functionality

**New**: `include/constants/battle_mode.h`

Defines the three battle mode constants with comments explaining their purpose.

**Modified**: `src/battle_setup.c` (36+ lines added)

Key functions:
- `BattleSetup_ConfigureTrainerBattle()`: Applies battle mode preference before battle starts
- Converts SINGLE ↔ DOUBLE based on player's setting
- Converts CONTINUE_SCRIPT ↔ CONTINUE_SCRIPT_DOUBLE modes
- Converts REMATCH ↔ REMATCH_DOUBLE modes
- Safety check: Forces singles if trainer has 1 Pokemon

**Modified**: `src/option_menu.c` (330+ lines added)

Key functions:
- `Task_OptionMenuProcessInput()`: Handles L/R button presses for page navigation
- `Task_OptionMenuProcessInput_Pg2()`: Input handler for page 2 options
- `Task_OptionMenuFadeIn_Pg2()`: Fade-in transition for page 2
- `DrawOptionsPg1()`: Renders page 1 options menu
- `DrawOptionsPg2()`: Renders page 2 options menu (Followers, Battle Mode)
- `BattleMode_ProcessInput()`: Handles left/right input for battle mode setting
- `BattleMode_DrawChoices()`: Renders 1v1/2v2/MIX choices with highlighting
- `SaveCurrentSettings()`: Extracted function to save options on page change
- `ReadAllCurrentSettings()`: Loads all option values from save data
- `Process_ChangePage()`: Cycles between pages 0 and 1
- `DrawTextOption()`: Updated to show page navigation dots

**Modified**: `src/new_game.c` (2 lines added)

Key changes:
- `SetDefaultOptions()`: Initializes battleMode to BATTLE_MODE_MIXED for new games

---

### Options Menu

**Modified**: `src/option_menu.c` (extensive restructuring)

The options menu was refactored into a multi-page system:

**Page 1 (Classic Options)**:
- Text Speed
- Battle Scene
- Battle Style
- Sound
- Button Mode
- Frame Type
- Cancel

**Page 2 (Extended Options)**:
- Followers (Show/Hide)
- Battle Mode (1v1/2v2/MIX)
- Cancel

Navigation is performed with L/R buttons, indicated by "{L_BUTTON}{R_BUTTON} PAGE" text in the header. The current page is shown with dots: filled circle for current page, small dot for other pages.

---

### Battle System

**Modified**: `src/battle_setup.c`

The battle setup system now checks the player's battle mode preference early in the battle initialization process. The conversion logic runs BEFORE the safety checks, ensuring that:

1. Player preference is respected first
2. Safety checks override preference if conditions aren't met
3. Trainer battle type is properly configured before scripts run

**Example Flow**:
- Player has DOUBLES mode enabled
- Trainer battle is configured as TRAINER_BATTLE_SINGLE
- System converts to TRAINER_BATTLE_DOUBLE
- Safety check: Trainer has 1 Pokemon → Force back to SINGLE
- Result: Battle is singles (safety override)

**Example Flow 2**:
- Player has SINGLES mode enabled
- Trainer battle is configured as TRAINER_BATTLE_DOUBLE
- System converts to TRAINER_BATTLE_SINGLE
- Safety checks pass
- Result: Battle is singles (preference applied)

---

## Technical Details

### Battle Mode Conversion Logic

The battle mode conversion happens in `BattleSetup_ConfigureTrainerBattle()` before any battle scripts execute:

```c
// Apply battle mode preference (SINGLES, DOUBLES, or MIXED)
if (gSaveBlock2Ptr->battleMode == BATTLE_MODE_SINGLES)
{
    // Force all battles to be singles
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_DOUBLE)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_SINGLE;
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_CONTINUE_SCRIPT_DOUBLE)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_CONTINUE_SCRIPT;
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_REMATCH_DOUBLE)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_REMATCH;
}
else if (gSaveBlock2Ptr->battleMode == BATTLE_MODE_DOUBLES)
{
    // Force all battles to be doubles
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_SINGLE)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_DOUBLE;
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_CONTINUE_SCRIPT)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_CONTINUE_SCRIPT_DOUBLE;
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_REMATCH)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_REMATCH_DOUBLE;
}
// BATTLE_MODE_MIXED: Keep original battle type (no conversion)

// Force single battle if trainer only has 1 pokemon OR player doesn't have 2 usable mons
if (GetTrainerPartySizeFromId(TRAINER_BATTLE_PARAM.opponentA) == 1
    || GetMonsStateToDoubles_2() != PLAYER_HAS_TWO_USABLE_MONS)
{
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_DOUBLE)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_SINGLE;
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_CONTINUE_SCRIPT_DOUBLE)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_CONTINUE_SCRIPT;
    if (TRAINER_BATTLE_PARAM.mode == TRAINER_BATTLE_REMATCH_DOUBLE)
        TRAINER_BATTLE_PARAM.mode = TRAINER_BATTLE_REMATCH;
}
```

The conversion affects all standard trainer battle modes:
- TRAINER_BATTLE_SINGLE ↔ TRAINER_BATTLE_DOUBLE
- TRAINER_BATTLE_CONTINUE_SCRIPT ↔ TRAINER_BATTLE_CONTINUE_SCRIPT_DOUBLE
- TRAINER_BATTLE_REMATCH ↔ TRAINER_BATTLE_REMATCH_DOUBLE

Special battle modes (two-opponent battles, tutorial battles, etc.) are not affected.

### Safety Checks

Two safety checks prevent invalid doubles battles:

**Check 1: Trainer Party Size**
```c
GetTrainerPartySizeFromId(TRAINER_BATTLE_PARAM.opponentA) == 1
```
If the trainer only has one Pokemon, the battle MUST be singles. This prevents a 2v1 battle where the opponent would have an empty second slot.

**Check 2: Player Usable Pokemon**
```c
GetMonsStateToDoubles_2() != PLAYER_HAS_TWO_USABLE_MONS
```
If the player doesn't have at least two non-fainted Pokemon, the battle MUST be singles. This prevents the player from entering a doubles battle with only one Pokemon.

### Multi-Page Options Menu

The options menu now supports multiple pages with L/R button navigation:

```c
static void Task_OptionMenuProcessInput(u8 taskId)
{
    if (JOY_NEW(L_BUTTON) || JOY_NEW(R_BUTTON))
    {
        SaveCurrentSettings(taskId);
        FillWindowPixelBuffer(WIN_OPTIONS, PIXEL_FILL(1));
        ClearStdWindowAndFrame(WIN_OPTIONS, FALSE);
        sCurrPage = Process_ChangePage(sCurrPage);
        CB2_InitOptionMenu();
    }
    // ... rest of input handling
}
```

**Page Navigation Flow**:
1. Player presses L or R button
2. Current settings are saved to prevent loss
3. Window buffer is cleared
4. Page number cycles (0 → 1 or 1 → 0)
5. Options menu re-initializes on new page

**Visual Page Indicators**:
```c
static void DrawTextOption(void)
{
    u8 pageDots[16] = _("");

    for (i = 0; i < PAGE_COUNT; i++)
    {
        if (i == sCurrPage)
            StringAppend(pageDots, gText_LargeDot);  // Filled circle
        else
            StringAppend(pageDots, gText_SmallDot);  // Small dot

        if (i < PAGE_COUNT - 1)
            StringAppend(pageDots, gText_Space);     // Space between dots
    }
    // Draw page indicators and navigation hint
}
```

Display format: "OPTION · ● PAGE  {L_BUTTON}{R_BUTTON} PAGE"
- First dot: Page 0 (classic options)
- Second dot: Page 1 (extended options)
- Filled circle indicates current page

### Battle Mode Input and Display

The battle mode setting uses the same pattern as other menu options:

```c
static u8 BattleMode_ProcessInput(u8 selection)
{
    if (JOY_NEW(RIGHT_BUTTON))
    {
        if (selection < BATTLE_MODE_MIXED)
            selection++;
    }
    else if (JOY_NEW(LEFT_BUTTON))
    {
        if (selection > BATTLE_MODE_SINGLES)
            selection--;
    }
    return selection;
}

static void BattleMode_DrawChoices(u8 selection)
{
    u8 styles[3];
    s32 xMid;

    styles[0] = 0;
    styles[1] = 0;
    styles[2] = 0;
    styles[selection] = 1;  // Highlight selected option

    DrawOptionMenuChoice(gText_BattleModeSingles, 104, YPOS_BATTLEMODE, styles[0]);
    xMid = GetStringRightAlignXOffset(FONT_NORMAL, gText_BattleModeDoubles, 132);
    DrawOptionMenuChoice(gText_BattleModeDoubles, xMid, YPOS_BATTLEMODE, styles[1]);
    DrawOptionMenuChoice(gText_BattleModeMixed, GetStringRightAlignXOffset(FONT_NORMAL, gText_BattleModeMixed, 198), YPOS_BATTLEMODE, styles[2]);
}
```

The three options (1v1, 2v2, MIX) are displayed horizontally with the selected option highlighted in green.

### Save Data Integration

The battle mode setting is stored in SaveBlock2 using a 2-bit bitfield:

```c
struct SaveBlock2
{
    // ... other fields
    u16 optionsBattleStyle:1;
    u16 optionsBattleSceneOff:1;
    u16 regionMapZoom:1;
    u16 battleMode:2;  // NEW: 2 bits = 4 possible values (only need 3)
    // ...
};
```

**Why 2 bits?**
- 1 bit = 2 values (insufficient)
- 2 bits = 4 values (sufficient for 3 modes + future expansion)
- Uses previously unused padding bits (no save size increase)

**Initialization for New Games**:
```c
static void SetDefaultOptions(void)
{
    // ... other defaults
    gSaveBlock2Ptr->battleMode = BATTLE_MODE_MIXED;  // Default: original behavior
}
```

### Adding a New Battle Mode

To add a fourth battle mode option (e.g., BATTLE_MODE_XX):

1. **Define constant** in `include/constants/battle_mode.h`:
   ```c
   #define BATTLE_MODE_XX 3  // Add after MIXED
   ```

2. **Add string definitions** in `include/strings.h`:
   ```c
   extern const u8 gText_BattleModeXX[];
   ```

3. **Add string data** in `src/strings.c`:
   ```c
   const u8 gText_BattleModeXX[] = _("{COLOR GREEN}{SHADOW LIGHT_GREEN}ROT");
   ```

4. **Update BattleMode_DrawChoices()** in `src/option_menu.c` to display 4 options

5. **Add conversion logic** in `src/battle_setup.c`:
   ```c
   else if (gSaveBlock2Ptr->battleMode == BATTLE_MODE_XX)
   {
       // Custom battle type conversion logic
   }
   ```

Note: The current 2-bit field supports up to 4 total modes (0-3).

---

## Testing

- **Singles Mode**: Set battle mode to 1v1. Challenge trainers that normally have doubles battles (e.g., some gym trainers). Verify all battles are singles.
- **Doubles Mode**: Set battle mode to 2v2. Challenge trainers that normally have singles battles. Verify all battles are doubles (except safety overrides).
- **Mixed Mode**: Set battle mode to MIX. Verify battles match original design (some singles, some doubles).
- **Safety Check - Trainer**: Set mode to 2v2. Battle a trainer with only 1 Pokemon. Verify battle is forced to singles.
- **Safety Check - Player**: Set mode to 2v2. Have only 1 non-fainted Pokemon. Verify battle is forced to singles.
- **Menu Navigation**: Open options menu. Press L/R buttons. Verify page transitions work smoothly.
- **Page Indicators**: Verify dots update correctly when changing pages (filled circle = current page).
- **Setting Persistence**: Change battle mode, save game, reload. Verify setting is retained.
- **Default Value**: Start new game. Verify battle mode defaults to MIXED.
- **Battle Transitions**: Test CONTINUE_SCRIPT and REMATCH battle types with all three modes.
- **Special Battles**: Verify special battles (multi-trainer, scripted) are not affected by the setting.
- **Option Display**: Verify all three options (1v1/2v2/MIX) display correctly with proper highlighting.

---

## ROM Impact

**ROM Size**: n/a
**RAM Impact**: Reuses existing save bits for battleMode
**Save Data**: 2 bits added to SaveBlock2 (used previously unused padding)

---

## Credits

- **Implementation**: [fisham33](https://github.com/fisham33)
