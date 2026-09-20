This guide documents the party selection system that lets a script force the player to choose a limited number of Pokémon from their party before a trainer battle, then restores the full party afterwards.

Credits: [fisham33](https://github.com/fisham33)

Built against pokeemerald-expansion 1.17.1.

Note that this feature was primarily built & documented here via AI. It has been manually reviewed & tested but inevitably the documentation will smell like Claude.

---
## Installation
Either pull this branch directly:
```bash
  git pull https://github.com/fisham-org/pokeemerald-expansion-features.git refs/heads/feature/select-mons-for-battle
```

Or add this repo as a remote, pull the branch, then (optionally) delete the remote:
```bash
  git remote add fisham-org https://github.com/fisham-org/pokeemerald-expansion-features
  git pull fisham-org feature/select-mons-for-battle
```

---

## Overview

`trainerbattle_selectmons` is a drop-in replacement for `trainerbattle_single` that inserts a Battle-Frontier-style party selection screen between the trainer's intro text and the battle itself. The player picks up to N Pokémon in order, battles with only those, and gets their full party back when the battle ends - win, lose or white out.

Note: a battle party limit number higher than 4 currently isn't supported but I can probably fix this if it's a big enough issue!!

https://github.com/user-attachments/assets/123de86a-a446-4b71-bf7b-8c62bb1c2afd

---

### Features

- Force the player to select N Pokémon from their party before a trainer battle
- Selection order is preserved - the first pick leads
- Player may select **fewer** than N (minimum 1)
- Party restored automatically, carrying all battle results (EXP, levels, evolutions, HP, status, PP) back onto the right party slots
- Script continues after the battle instead of whiting out, with `VAR_RESULT` set to the battle outcome
- Cancelling the selection screen restores the party and cleanly ends the script
- Talking to an already-defeated trainer skips straight to the post-battle script
- Reuses the existing Battle Frontier data structures - no new save data, flags or vars
- Bonus helper macro `trainerbattle_continuescript` for a normal battle that continues the script on loss e.g. a gym leader or important story battle

---

## Usage

### The macro

```
trainerbattle_selectmons trainer, intro_text, lose_text, post_battle_script, num_pokemon
```

| Parameter | Meaning |
| --- | --- |
| `trainer` | Trainer ID constant, e.g. `TRAINER_ROXANNE_1` |
| `intro_text` | Text shown *before* the selection screen |
| `lose_text` | Trainer's text on player defeat |
| `post_battle_script` | Script entered after the battle, with the party already restored |
| `num_pokemon` | How many Pokémon the player may bring (**1-4**, see Limitations) |

The caller is responsible for `lock` and `faceplayer`:

```asm
RustboroCity_Gym_EventScript_Roxanne::
	lock
	faceplayer
	trainerbattle_selectmons TRAINER_ROXANNE_1, RustboroCity_Gym_Text_RoxanneIntro, RustboroCity_Gym_Text_RoxanneDefeat, RustboroCity_Gym_EventScript_PostBattleHandler, 3
	end
```

### The post-battle script

`post_battle_script` is entered with the party **already restored** and `VAR_RESULT` holding the battle outcome (`B_OUTCOME_WON` = 1, `B_OUTCOME_LOST` = 0). It is also entered directly, with `VAR_RESULT = B_OUTCOME_WON`, when the player talks to an already-defeated trainer - so it needs to handle the repeat-conversation case too.

You do **not** need to restore the party yourself. You **do** need to handle the loss branch and to `release`/`releaseall`.

```asm
RustboroCity_Gym_EventScript_PostBattleHandler::
	switch VAR_RESULT
	case 1, RustboroCity_Gym_EventScript_RoxanneWon
	case 0, RustboroCity_Gym_EventScript_WhiteOut
	end

RustboroCity_Gym_EventScript_RoxanneWon::
	@ First win? Run the badge ceremony rather than ordinary dialogue
	goto_if_unset FLAG_BADGE01_GET, RustboroCity_Gym_EventScript_RoxanneDefeated
	specialvar VAR_RESULT, ShouldTryRematchBattle
	goto_if_eq VAR_RESULT, TRUE, RustboroCity_Gym_EventScript_RoxanneRematch
	msgbox RustboroCity_Gym_Text_RoxannePostBattle, MSGBOX_DEFAULT
	release
	end

RustboroCity_Gym_EventScript_WhiteOut::
	fadescreen FADE_TO_BLACK
	special SetCB2WhiteOut
	waitstate
	end
```

A complete worked example - the Rustboro Gym converted to Poryscript with Roxanne as a 3-Pokémon selectmons battle, including badge ceremony, TM reward and rematch handling - ships in `data/maps/RustboroCity_Gym/scripts.pory`. `Debug_EventScript_Script_1` triggers it from the debug menu.

---

## What Changed and Why

### Data

1. **Party selection limit** (`src/party_menu.c`)
   - `static EWRAM_DATA u8 sPartySelectionLimit` overrides the Battle Frontier's facility-derived selection count. `0` means "use the facility default", so the frontier is untouched when the feature is idle.

2. **Party backup** (`src/script_pokemon_util.c`)
   - `sSelectMonsBackupParty[PARTY_SIZE]` plus a count and a restore flag. A dedicated static buffer rather than `SavePlayerParty()`/`LoadPlayerParty()`, because the battle engine's own auto-save writes over `gSaveBlock1Ptr->playerParty` mid-battle and would destroy the backup.

3. **Selection order** (existing)
   - Reuses `gSelectedOrderFromParty[]` and `FRONTIER_DATA_SELECTED_MON_ORDER`.

---

### Core functionality

**`src/script_pokemon_util.c`**

| Function | Role |
| --- | --- |
| `ChoosePartyForStandardBattle()` | Special. Reads the count from `VAR_0x8004`, clamps it, sets the selection limit and opens the half-party UI via `InitChooseHalfPartyForBattle()`. |
| `CB2_ReturnFromChoosingParty()` | Sets `VAR_RESULT` to `FALSE` if `gSelectedOrderFromParty[0] == 0` (cancelled) else `TRUE`, clears the limit, returns to the field. |
| `SaveSelectMonsParty()` | Special. Copies the full party into the backup and arms the restore flag. |
| `LoadSelectMonsParty()` | Special. Restores the backup, writes the battle-affected copies of the selected Pokémon back into their original slots, then calls `SavePlayerParty()` so the result survives a whiteout warp. Early-returns if not armed. |
| `RestoreSelectMonsPartyAfterBattle()` | C-side safety net called from `CB2_EndTrainerBattle()`. |
| `IsSelectMonsBattleActive()` | Exported predicate for downstream whiteout handling (e.g. Nuzlocke rules). |

The restore is order-aware: `gSelectedOrderFromParty` is 1-indexed into the *original* party, so `LoadSelectMonsParty()` snapshots the compacted battle party, restores the backup wholesale, then copies each battle-affected Pokémon back to `gSelectedOrderFromParty[i] - 1`.

**`src/party_menu.c`**

- `SetPartySelectionLimit()` / `ClearPartySelectionLimit()` - new exported setters.
- `GetMaxBattleEntries()` - returns the limit when set, clamped down to `gPlayerPartyCount`, so a 3-Pokémon requirement still works with a 2-Pokémon party.
- `GetMinBattleEntries()` - returns `1` when the limit is set, which is what allows bringing fewer than the maximum.
- `CheckBattleEntriesAndGetMessage()` - the duplicate-entry loops now skip empty slots. Without this, an unfilled slot compared as slot 0 and the menu rejected the selection with "Pokémon can't be the same".

**`src/battle_setup.c`**

- `RestoreSelectMonsPartyAfterBattle()` added to `CB2_EndTrainerBattle()`, right after `HandleBattleVariantEndParty()`. This is what makes a loss safe - the wrapper script does not necessarily run on the whiteout path, so the restore has to happen in C.

**`data/specials.inc`**

- `ChoosePartyForStandardBattle`, `SaveSelectMonsParty`, `LoadSelectMonsParty`.

---

### Script macros (`asm/macros/event.inc`)

`trainerbattle_selectmons` expands to:

1. `checktrainerflag` → if already defeated, set `VAR_RESULT = B_OUTCOME_WON` and jump straight to `post_battle_script`.
2. `msgbox \intro_text` - shown before the selection screen, since the engine's own intro snippet is disabled.
3. `special SaveSelectMonsParty`.
4. `fadescreen FADE_TO_BLACK`, `setvar VAR_0x8004, \num_pokemon`, `special ChoosePartyForStandardBattle`, `waitstate`.
5. `VAR_RESULT == 0` → restore party, `releaseall`, `end`.
6. Otherwise `special ReducePlayerPartyToSelectedMons`, then store the order via `FRONTIER_UTIL_FUNC_SET_DATA` / `FRONTIER_DATA_SELECTED_MON_ORDER`.
7. Raw `trainerbattle` whose return address is an internal wrapper label.
8. Wrapper: `special LoadSelectMonsParty`, `specialvar VAR_RESULT, GetBattleOutcome`, `goto \post_battle_script`.

The raw `trainerbattle` flags are `isDouble = FALSE`, `playMusicA = TRUE`, `playMusicB = FALSE`, `isRematch = FALSE`, `continueScript = FALSE`, `facePlayer = FALSE`, `earlyRival = FALSE`, `skipFlagCheck = TRUE`.

- **`skipFlagCheck = TRUE`** - the macro already ran its own `checktrainerflag`, and the party has been reduced by this point, so the engine must not bail out to its own post-battle path.
- **`continueScript = FALSE`** - counter-intuitive, but in 1.17 `BattleSetup_ConfigureTrainerBattle()` pushes `gotopostbattlescript` + `return` when `continueScript` is TRUE and `gotobeatenscript` + `releaseall` + `end` when it is FALSE. Only `gotobeatenscript` jumps to the return address unconditionally, which is what routes control into the wrapper after both a win and a loss.
- **`facePlayer = FALSE`** - the caller handles `lock` and `faceplayer`.

---

### Restoration paths

| Path | Trigger | Notes |
| --- | --- | --- |
| C side | `CB2_EndTrainerBattle()` → `RestoreSelectMonsPartyAfterBattle()` | Always runs at the end of a trainer battle. Covers loss/whiteout, where the wrapper script may never execute. |
| Script side | wrapper label → `special LoadSelectMonsParty` | Runs on the normal return path. Early-returns because the C-side restore already disarmed the flag. |

The script-side call is guaranteed to have run before `post_battle_script` reads the party, and the C-side call is guaranteed to run at all.

---

### Flow

```
lock / faceplayer (caller)
    ↓
checktrainerflag ──yes──→ VAR_RESULT = B_OUTCOME_WON ──→ post_battle_script
    ↓ no
msgbox intro_text
    ↓
special SaveSelectMonsParty      (backup + arm restore flag)
    ↓
fadescreen FADE_TO_BLACK
setvar VAR_0x8004, num_pokemon
special ChoosePartyForStandardBattle  →  party selection menu
    ↓
  ┌─ VAR_RESULT = 0 (cancel) ─→ LoadSelectMonsParty → releaseall → end
  │
  └─ VAR_RESULT = 1 (confirm)
        ↓
     ReducePlayerPartyToSelectedMons
     CallFrontierUtilFunc (SET_DATA / SELECTED_MON_ORDER)
        ↓
     trainerbattle (skipFlagCheck=TRUE, continueScript=FALSE)
        ↓
     [battle]
        ↓
     CB2_EndTrainerBattle → RestoreSelectMonsPartyAfterBattle  ← restore happens here
        ↓
     gotobeatenscript → wrapper
        ↓
     VAR_RESULT = GetBattleOutcome
        ↓
     goto post_battle_script
```

---

## Testing

No automated coverage - this is field/UI behaviour driven by event scripts. You can verify manually via debug script 1 (Roxanne, limit to 3 Pokémon):

- Selection screen appears after the intro text, not before it
- Selecting the full N works; selecting fewer works without a "Pokémon can't be the same" rejection
- Selected Pokémon appear in battle in the chosen order
- A 3-Pokémon requirement with a 2-Pokémon party clamps to 2
- Cancelling restores the full party and ends the script with the player unlocked
- Win → full party back, with EXP/levels/evolutions/HP/status/PP carried onto the correct original slots
- Lose → full party back, whiteout branch runs, party state survives the warp
- Non-selected Pokémon come back untouched
- `VAR_RESULT` is 1 on win, 0 on loss when `post_battle_script` is entered
- Badge ceremony and TM reward fire automatically on the first win, without re-talking to the leader
- Talking to the already-defeated leader goes straight to post-battle dialogue, with no selection screen
- Rematch path still reachable via `ShouldTryRematchBattle`

---

## Limitations

- **`num_pokemon` must be 1-4.** `gSelectedOrderFromParty` is sized `MAX_FRONTIER_PARTY_SIZE` (4), so 5 or 6 overruns the array. Widening it to `PARTY_SIZE` along with the loops in `CursorCb_Enter()`, `ReducePlayerPartyToSelectedMons()` and `LoadSelectMonsParty()` would lift the cap.
- **Single battles only.** The macro hard-codes `isDouble = FALSE`; a doubles variant would need its own macro and a minimum-of-2 rule. Note this doesn't apply if you use my [Battle Mode Toggle](https://github.com/fisham-org/pokeemerald-expansion-features/wiki/Battle-Mode-Toggle-(Extended-Options-menu)
- **Caller must `lock` and `faceplayer`** before invoking the macro.
- **The post-battle script owns the loss branch.** There is no default whiteout; omit the `case 0` handler and the player is stuck after a loss.

---

## Credits

**Implementation:** [fisham33](https://github.com/fisham33)