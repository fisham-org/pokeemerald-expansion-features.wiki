# Select Mons for Battle
This guide documents the party selection system that allows players to choose a specific number of Pokémon from their party before starting a trainer battle.

Credits: [fisham33](https://github.com/fisham33)

---
## Installation
Either pull this branch directly:
```
  git pull https://github.com/fisham-org/pokeemerald-expansion-features.git refs/heads/feature/select-mons-for-battle
```

Or add this repo as a remote, pull the branch, then (optionally) delete the remote:
```
  git remote add fisham-org https://github.com/fisham-org/pokeemerald-expansion-features
  git pull fisham-org feature/select-mons-for-battle
```

---

## Overview
This feature adds the ability to create trainer battles where the player must select a limited number of Pokemon from their party before battle begins. 

https://github.com/user-attachments/assets/123de86a-a446-4b71-bf7b-8c62bb1c2afd

---
### Features
- Force player to select a specified number of Pokemon from party before battle (1-6 configurable)
- Supports both single and double battles
- Automatic party save and restore around battle
- Battle continues script on loss instead of whiteout
- Graceful cancellation handling returns to normal script flow
- Uses existing Battle Frontier data structure/pattern
- Helper macro `trainerbattle_selectmons` for easy script integration

---
## What Changed and Why

### Constants & Data Structure
1. **Party Selection Limit** (`src/party_menu.c`):
   - New static variable `sPartySelectionLimit` to override Battle Frontier defaults
   - Allows 1-6 Pokemon selection for standard battles

2. **Selected Order Storage** (existing):
   - Uses `gSelectedOrderFromParty[MAX_FRONTIER_PARTY_SIZE]` array
   - Stores in `FRONTIER_DATA_SELECTED_MON_ORDER` via frontier utility functions

3. **Special Function** (`data/specials.inc`):
   - Added `def_special ChoosePartyForStandardBattle`
   - Reads party limit from VAR_0x8004
   - Returns success/failure in VAR_RESULT

---

### Core Functionality

**New: `src/script_pokemon_util.c`**

Key functions:
- `ChoosePartyForStandardBattle()` - Initiates party selection with VAR_0x8004 limit
- `CB2_ReturnFromChooseVGCParty()` - Callback that sets VAR_RESULT based on selection

**Modified: `src/party_menu.c` (+27 lines)**

Key functions:
- `SetPartySelectionLimit(u8 limit)` - Override Battle Frontier default selection count
- `ClearPartySelectionLimit()` - Reset to default behavior after battle
- `GetMaxBattleEntries()` - Modified to check sPartySelectionLimit first
- `GetMinBattleEntries()` - Modified to check sPartySelectionLimit first

**Modified: `src/battle_setup.c` (+30 lines, -14 deletions)**

Key functions:
- `ConvertDoubleToSingleIfNeeded()` - Helper extracted from main battle config
- `BattleSetup_ConfigureTrainerBattle()` - Refactored to use helper function twice

**Modified: `src/overworld.c` (+1 line)**

Changes:
- Added `#include "load_save.h"` for save/load functions

---

### Script Macros

**New: `asm/macros/event.inc` (+30 lines)**

New macros:
- `trainerbattle_continuescript` - Trainer battle that continues script on loss
- `trainerbattle_selectmons` - Complete party selection + battle flow with auto-restore

The `trainerbattle_selectmons` macro:
1. Saves current party
2. Fades to black
3. Opens party selection menu (a specified number of Pokemon)
4. If cancelled: restores party and releases
5. If confirmed: reduces party to selected mons, saves order, starts battle
6. Post-battle script handles party restoration

---

### Debug Example

**Modified: `data/scripts/debug.inc` (+42 lines, -2 deletions)**

New scripts:
- `Debug_EventScript_Script_2` - Example using `trainerbattle_selectmons` with Roxanne (2 mon limit)
- `Debug_EventScript_PostBattleRestoreParty` - Post-battle handler that restores party
- `Debug_EventScript_RestoreParty` - Utility to restore party and save order
- `Debug_EventScript_WhiteOut` - Handles loss scenario with whiteout

---

## Technical Details

### Using the `trainerbattle_selectmons` Macro

The macro signature is:
```assembly
trainerbattle_selectmons trainer, intro_text, lose_text, post_battle_script, num_pokemon
```

**Parameters:**
- `trainer`: Trainer ID constant (e.g., TRAINER_ROXANNE_1)
- `intro_text`: Text shown before battle
- `lose_text`: Text shown when player loses
- `post_battle_script`: Script to execute after battle (handles restoration)
- `num_pokemon`: Number of Pokemon to select (1-6)

**Example:**
```assembly
trainerbattle_selectmons TRAINER_ROXANNE_1, RoxanneIntro, RoxanneDefeat, PostBattle_RestoreParty, 2
```

### Post-Battle Script Pattern

Your post-battle script should:
1. Call a restoration subroutine that:
   - Saves selected order: `setvar VAR_0x8004, FRONTIER_UTIL_FUNC_SAVE_PARTY` + `special CallFrontierUtilFunc`
   - Restores full party: `special LoadPlayerParty`
   - Returns to caller
2. Check VAR_RESULT to determine win (1) or loss (0)
3. Branch accordingly

**Example:**
```assembly
PostBattle_Restore::
    call RestorePartySubroutine
    switch VAR_RESULT
    case 1, Script_PlayerWon
    case 0, Script_PlayerLost
    end

RestorePartySubroutine::
    setvar VAR_0x8004, FRONTIER_UTIL_FUNC_SAVE_PARTY
    special CallFrontierUtilFunc
    special LoadPlayerParty
    return
```

### How Party Selection Works

1. **Setup Phase:**
   - Macro calls `special SavePlayerParty` to backup full party
   - Fades screen to black for transition
   - Sets VAR_0x8004 to desired Pokemon count
   - Calls `special ChoosePartyForStandardBattle`

2. **Selection Phase:**
   - `ChoosePartyForStandardBattle()` clamps input to 1-6 range
   - Calls `SetPartySelectionLimit()` to override default
   - Opens half-party selection UI via `InitChooseHalfPartyForBattle()`
   - Player selects a specified number of Pokemon in order
   - On confirm: stores selection in `gSelectedOrderFromParty[]`
   - On cancel: array index 0 = 0

3. **Battle Phase:**
   - If confirmed (VAR_RESULT = 1):
     - `special ReducePlayerPartyToSelectedMons` shrinks party
     - Stores order in `FRONTIER_DATA_SELECTED_MON_ORDER`
     - Starts trainer battle
   - If cancelled (VAR_RESULT = 0):
     - Restores party immediately
     - Releases and ends script

4. **Restoration Phase:**
   - Post-battle script must manually call `special LoadPlayerParty`
   - Should also save selected order before restoring (optional but recommended)
   - Calls `ClearPartySelectionLimit()` automatically on callback

### Double Battle Handling

The `ConvertDoubleToSingleIfNeeded()` helper prevents issues when:
- Trainer has only 1 Pokemon (can't do doubles)
- Player doesn't have 2 usable mons (`GetMonsStateToDoubles_2() != PLAYER_HAS_TWO_USABLE_MONS`)

Automatically converts:
- `TRAINER_BATTLE_DOUBLE` → `TRAINER_BATTLE_SINGLE`
- `TRAINER_BATTLE_CONTINUE_SCRIPT_DOUBLE` → `TRAINER_BATTLE_CONTINUE_SCRIPT`
- `TRAINER_BATTLE_REMATCH_DOUBLE` → `TRAINER_BATTLE_REMATCH`

This function is called twice in `BattleSetup_ConfigureTrainerBattle()`:
1. After converting singles to doubles (BATTLE_MODE_FORCE_DOUBLE)
2. At the end of configuration (all cases)

### Data Flow Diagram

```
Script starts
    ↓
special SavePlayerParty (backup full party)
    ↓
fadescreen FADE_TO_BLACK
    ↓
setvar VAR_0x8004, num_pokemon (e.g., 2)
    ↓
special ChoosePartyForStandardBattle
    ↓
    [Party Selection Menu]
    ↓
Player selects mons OR cancels
    ↓
goto_if_eq VAR_RESULT, 0, cancelled
    ↓
┌──────────────┴──────────────┐
│                             │
Cancelled (0)              Confirmed (1)
│                             │
special LoadPlayerParty    special ReducePlayerPartyToSelectedMons
releaseall                    │
end                           Save order to FRONTIER_DATA
                              │
                           Start Battle
                              │
                        [Battle occurs]
                              │
                        Post-battle script
                              │
                        Restore party + order
                              │
                        Check VAR_RESULT
                         ┌──────┴──────┐
                       Win (1)      Loss (0)
                         │              │
                    Victory flow   Loss flow
```

---

## Testing

- ✅ Select 1-6 Pokemon from party before battle
- ✅ Party selection menu shows correct min/max limits
- ✅ Selected Pokemon appear in battle in chosen order
- ✅ Cancel party selection restores full party and ends script
- ✅ Win battle → VAR_RESULT = 1, party restored
- ✅ Lose battle → VAR_RESULT = 0, party restored
- ✅ Selected order saved to Battle Frontier data correctly
- ✅ Double battles convert to singles if player has < 2 usable mons
- ✅ Double battles convert to singles if trainer has only 1 mon
- ✅ Debug Script 2 functions correctly with Roxanne (2 mon limit)
- ✅ Party restoration works in both win and loss scenarios

---

## Rom Impact

**Size:** ~1-2KB added (across both commits)

**Compatibility:**
- No save data changes (uses existing Battle Frontier structures)
- No flag or variable assignments needed

**Performance:** Negligible (only runs during scripted events)

---

## Credits

**Implementation:** fisham33 - Complete feature implementation and refactoring

**Branch:** https://github.com/fisham33/pokeemerald-expansion/commit/57ad78b6791f0f8af501bf79dd95726002eb8fba
