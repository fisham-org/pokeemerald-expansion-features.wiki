This guide documents **Flexible OW Field Moves**, a field move system that lets players use field moves through key items, or from a party Pokemon that is *able to learn* the move, instead of requiring a party Pokemon that knows the HM move directly.

This was renamed from Modern QoL Field Moves on 2026/09/20.

Credits:
- [psf](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves): initial qol-field-moves branch
- [cawtds](https://github.com/rh-hideout/pokeemerald-expansion/pull/6660): field move refactor
- [fisham33](https://github.com/fisham33): this feature branch

Built against pokeemerald-expansion 1.17.1.

Note that this feature was primarily built & documented here via AI. It has been manually reviewed & tested but inevitably the documentation will smell like Claude.

---
## Installation
Either pull this branch directly:
```bash
  git pull https://github.com/fisham-org/pokeemerald-expansion-features.git refs/heads/feature/flexible-ow-field-moves
```

Or add this repo as a remote, pull the branch, then (optionally) delete the remote:
```bash
  git remote add fisham-org https://github.com/fisham-org/pokeemerald-expansion-features
  git pull fisham-org flexible-ow-field-moves
```

---

## Overview

This feature modernises the field move system by:
- allowing Pokemon who can learn an HM move to use it once it has been unlocked (i.e. by receiving a gym badge as defined in `field_move.c`).
- introducing key items that allow players to use field moves (Cut, Fly, Surf, Strength, Flash, Rock Smash, Waterfall, and Dive) without needing Pokemon that know these moves.

This provides a quality-of-life improvement similar to modern Pokemon games, reducing the need for HM slaves, while maintaining badge requirements.

The whole system sits behind a single config toggle, `OW_FIELD_MOVE_TOOLS`, and everything that maps a field move to its tool lives in one table, so adding, removing or disabling a tool touches one place. See [Configuration](#configuration).

https://github.com/user-attachments/assets/576bf38e-5397-46fe-b1b6-661f77715320

https://github.com/user-attachments/assets/0d32b5ff-8b6d-4fc2-8513-02dc349d5a6c

---

### Features
Players can use field moves through key items (e.g. ITEM_CUT_TOOL, ITEM_SURF_TOOL) without requiring Pokemon to know Cut, Surf, etc. The system automatically checks for both Pokemon with the move and the corresponding key item, prioritising Pokemon if available.

- Use field moves via key items instead of needing Pokemon to learn moves
- Have your party Pokemon use HM moves they can learn, without needing them to learn them
- Eight field move tools covering all traditional HM moves
- Badge/unlock requirements still enforced for game progression
- Dynamic text showing whether Pokemon or item was used
- Party menu streamlined by removing redundant field move options (i.e. only Fly and Flash are available in the Pokemon menu)
- Field moves without a tool (Dig, Secret Power, Soft-Boiled, Sweet Scent, Teleport, Rock Climb, Defog) keep vanilla behaviour
- Backwards compatible with Pokemon-based field move usage
- Compile-time toggle to revert to vanilla field move lookups
- Automated tests in `test/field_move.c`

---

## What Changed and Why

### Constants & Data Structure

1. **New Item Constants** (include/constants/items.h):
   - ITEM_CUT_TOOL
   - ITEM_FLY_TOOL
   - ITEM_SURF_TOOL
   - ITEM_STRENGTH_TOOL
   - ITEM_FLASH_TOOL
   - ITEM_ROCK_SMASH_TOOL
   - ITEM_WATERFALL_TOOL
   - ITEM_DIVE_TOOL

2. **Field Move Source Tracking** (include/field_move.h):
   - New enum values: FIELD_MOVE_SOURCE_POKEMON, FIELD_MOVE_SOURCE_ITEM
   - Tracks whether field move was activated via Pokemon or item

3. **No Save Data Changes**: Feature adds no new flags or save block modifications

4. **Text String IDs** (data/text/surf.inc):
   - gText_WantToSurfWithPokemon
   - gText_MonHelpedSurf
   - gText_WantToSurfWithItem
   - gText_PlayerUsedSurfItem
   - gText_CantSurf

---

### Core Functionality

**New**: `src/field_move_tools.c` / `include/field_move_tools.h`

Owns everything that maps a field move to its tool, so no other file hardcodes a list of moves or items:

- `gFieldMoveTools[]`: per-`enum FieldMove` table of `{ keyItem, partyMenuPolicy }`
- `FieldMoveTool_GetKeyItem()`: the tool that stands in for a field move, or `ITEM_NONE`
- `FieldMoveTool_HasKeyItem()`: whether the bag holds that tool
- `FieldMoveTool_GetPartyMenuFieldMoves()`: the field moves the party menu should list

**New**: `include/config/field_move_tools.h`

`OW_FIELD_MOVE_TOOLS` turns the whole system on or off at compile time. See [Configuration](#configuration).

**New Functions** in `src/field_move.c`:

Key functions:
- `SetFieldMoveSource()`: Sets whether move used via Pokemon or item
- `GetFieldMoveSource()`: Retrieves current field move source type
- `CanUseFly()`: Checks party for Fly-capable Pokemon or Fly Tool
- `CanUseFlash()`: Checks party for Flash-capable Pokemon or Flash Tool
- `FieldCallback_Surf()`: Initializes surf script when triggered by item

**Modified**: `src/item_use.c`

Key functions:
- `ItemUseOutOfBattle_Cut()`: Handles Cut Tool usage on field
- `ItemUseOutOfBattle_Fly()`: Handles Fly Tool, opens region map
- `ItemUseOutOfBattle_Surf()`: Initiates surfing via Surf Tool
- `ItemUseOutOfBattle_Strength()`: Activates Strength for boulder pushing
- `ItemUseOutOfBattle_Flash()`: Illuminates dark caves with Flash Tool
- `ItemUseOutOfBattle_RockSmash()`: Breaks rocks with Rock Smash Tool
- `ItemUseOutOfBattle_Waterfall()`: Climbs waterfalls with Waterfall Tool
- `ItemUseOutOfBattle_Dive()`: Dives underwater with Dive Tool
- `ItemUseOnFieldCB_Cut()`: Callback after Cut Tool is used; hands straight to `EventScript_CutTree`
- `ItemUseOnFieldCB_Surf()`: Callback after Surf Tool is used
- `Task_OpenRegisteredFly()`: Task for registered Fly Tool item

**Modified**: `src/scrcmd.c`

Key functions:
- `ScrCmd_checkfieldmove()`: checks Pokemon and then the tool, via `FieldMoveTool_GetKeyItem()`

**Modified**: `src/party_menu.c`

Key functions:
- `SetPartyMonFieldSelectionActions()`: upstream's double loop is replaced by one call to `FieldMoveTool_GetPartyMenuFieldMoves()` - about a 14 line delta on upstream
- `SetUpFieldMove_Surf()`: Removed Pokemon check, now item-based
- `SetUpFieldMove_Fly()`: Added CanUseFly() check for Pokemon/item

---

### Field Interaction

**Modified**: `src/field_control_avatar.c`

Updates player interaction checks to support item-based field moves. The badge checks move out of here and into the scripts.

**Modified**: `src/field_effect.c`

Adjusts field effect handling for the item-sourced field moves.

**Modified**: `src/fldeff_flash.c`

Integrates Flash Tool into cave illumination system.

---

### Event Scripts

**Modified**: `data/event_scripts.s`

Adds `Text_PlayerUsedFieldTool`, the shared "{PLAYER} used {STR_VAR_2}!" string used by the item branches in `field_move_scripts.inc`.

**Modified**: `data/scripts/field_move_scripts.inc`

Extensive refactoring of field move scripts to handle both Pokemon and item sources. Scripts now check field move source and display appropriate text.

**Unmodified**: `data/scripts/flash.inc`

The Flash Tool reuses the vanilla `EventScript_UseFlash`. Everything the tool needs to check (badge, cave, cave still dark) is checked in `ItemUseOutOfBattle_Flash()` before the script runs, so the script itself stays identical to upstream.

**Modified**: `data/scripts/surf.inc`

Refactored Surf script to differentiate between Pokemon-assisted and item-assisted surfing.

**Modified**: `include/event_scripts.h`

Declares `EventScript_CutTree` so the Cut Tool's field callback can run it. The other tools target scripts that upstream already declares here.

---

### Item Definitions

**Modified**: `src/data/items.h`

Defines all eight field move tools with the following properties:
- **Pocket**: POCKET_KEY_ITEMS (cannot be sold or discarded)
- **Type**: ITEM_USE_FIELD (usable outside battle)
- **Price**: 0 (key items are not purchasable)
- **Importance**: 1 (cannot be tossed)
- **Icons**: Currently using QuestionMark placeholder graphics
- **Descriptions**: Placeholder text (to be customised)

Each tool has a dedicated `fieldUseFunc` that triggers the appropriate field move logic.

---

### Header Updates

**Modified**: `include/field_move.h`

Declares field move source enum and new function prototypes.

**Modified**: `include/item_use.h`

Adds prototypes for all eight field move tool functions.

**Modified**: `include/constants/items.h`

Defines constants for the eight new field move tools.

---

## Configuration

`include/config/field_move_tools.h`:

```c
#define OW_FIELD_MOVE_TOOLS             TRUE
```

- **TRUE**: `checkfieldmove` falls back to a tool when no party Pokemon can use the move, the six replaced moves are dropped from the party menu, and Fly and Flash are listed for any Pokemon that could learn them.
- **FALSE**: field move lookups behave as upstream - no item fallback, and the party menu lists a field move only when the Pokemon knows it.

The toggle covers the code that *looks for* the tools. The eight items keep their field use functions either way, so a build with the toggle off should simply never hand them to the player. The relaxed checks in `field_control_avatar.c` (which moved the badge tests into the scripts) also stay relaxed; the scripts still refuse correctly, they just refuse a step later than upstream does.

---

## Technical Details

### Gating field moves in `field_move.c`
The upstream field move refactor simplifies how developers can interact with field moves in pokeemerald-expansion. This feature branch can enable or disable field moves (HMs and other field moves e.g. Dig, Secret Power) in a straightforward approach:
```c
static bool32 IsFieldMoveUnlocked_Cut(void)
{
    return FlagGet(FLAG_BADGE01_GET);
}

static bool32 IsFieldMoveUnlocked_Flash(void)
{
    return FlagGet(FLAG_BADGE02_GET);
}
...
#if OW_ROCK_CLIMB_FIELD_MOVE == TRUE
static bool32 IsFieldMoveUnlocked_RockClimb(void)
{
    return TRUE;
}
#endif
...
static bool32 IsFieldMoveUnlocked_SecretPower(void)
{
    return TRUE;
}
```

### Field Move Source Tracking

The system uses a static variable `sFieldMoveSource` to track whether the current field move was initiated by a Pokemon or an item:

```c
static u8 sFieldMoveSource = FIELD_MOVE_SOURCE_POKEMON;

void SetFieldMoveSource(u8 source)
{
    sFieldMoveSource = source;
}

u8 GetFieldMoveSource(void)
{
    return sFieldMoveSource;
}
```

This allows event scripts to display context-appropriate dialogue (e.g. "{POKEMON} helped you SURF!" vs "You used the SURF TOOL!").

### Item-Based Field Move Activation

When a field move tool is used, the following process occurs:

1. **Context Check**: `ItemUseOutOfBattle_*` validates that the move can be used here (facing a tree, facing water, standing on a dive spot, in a dark cave, and so on) and that the badge has been earned
2. **Script Execution**: the field callback runs the same event script the party menu and the overworld use
3. **Source Assignment**: the script's `checkfieldmove` sets `sFieldMoveSource`
4. **Text Display**: the script branches to its Pokemon or item text on the result

Every tool reuses the shared script rather than a tool-specific one, so the Pokemon-first priority rule applies no matter how the move was triggered. Example for Cut:

```c
void ItemUseOutOfBattle_Cut(u8 taskId)
{
    if (CheckObjectGraphicsInFrontOfPlayer(OBJ_EVENT_GFX_CUTTABLE_TREE))
    {
        sItemUseOnFieldCB = ItemUseOnFieldCB_Cut;
        SetUpItemUseOnFieldCallback(taskId);
    }
    else
        DisplayDadsAdviceCannotUseItemMessage(taskId, gTasks[taskId].tUsingRegisteredKeyItem);
}

static void ItemUseOnFieldCB_Cut(u8 taskId)
{
    // EventScript_CutTree picks the Pokemon or the item path itself, the same way
    // the other field move tools let their script decide.
    LockPlayerFieldControls();
    ScriptContext_SetupScript(EventScript_CutTree);
    DestroyTask(taskId);
}
```

`CheckObjectGraphicsInFrontOfPlayer` also sets `VAR_LAST_TALKED`, which is what `EventScript_CutTree` applies the cut animation to, so the bag path and the overworld path both arrive at the script with the same state.

**Flash is the exception that checks the most in C.** `EventScript_UseFlash` only animates and sets the flash level - it has no guards of its own - so `ItemUseOutOfBattle_Flash()` mirrors every condition `SetUpFieldMove_Flash()` applies for the party menu (badge, `gMapHeader.cave`, and `FLAG_SYS_USE_FLASH` not yet set) before running it.

### Pokemon vs Item Priority

`ScrCmd_checkfieldmove` implements the priority system:

1. **First priority**: check the party for a Pokemon that can use the move
2. **Second priority**: if no Pokemon qualifies, check for the corresponding key item
3. **Result**: party slot index if a Pokemon qualifies, `PARTY_SIZE + 1` if the item does, `PARTY_SIZE` if neither

`FieldMoveTool_GetKeyItem()` reads `gFieldMoveTools[]` and returns `ITEM_NONE` for any field move without a tool - and for every field move when `OW_FIELD_MOVE_TOOLS` is off, which is what reverts this command to vanilla behaviour in one step.

**What "can use" means depends on the field move.** Moves that have a tool (Cut, Fly, Surf, Strength, Flash, Rock Smash, Waterfall, Dive) only need a Pokemon that *could learn* them - that is the HM-slave-free part of the feature. Every other field move (Secret Power, Dig, Soft-Boiled, Sweet Scent, Teleport, Rock Climb, Defog) keeps the vanilla requirement that the Pokemon actually *knows* the move. Without that split, `checkfieldmove FIELD_MOVE_SECRET_POWER` in `secret_base.inc` would succeed for nearly every Pokemon in the game, since almost anything can be taught Secret Power.

The command also keeps the upstream contract intact: it calls `Script_RequestEffects(SCREFF_V1)`, honours the `checkUnlocked` macro argument, and still writes the found species to `gSpecialVar_0x8004`.

```c
bool8 ScrCmd_checkfieldmove(struct ScriptContext *ctx)
{
    enum FieldMove fieldMove = ScriptReadByte(ctx);
    bool32 doUnlockedCheck = ScriptReadByte(ctx);
    enum Move move;
    u16 keyItem;

    Script_RequestEffects(SCREFF_V1);

    gSpecialVar_Result = PARTY_SIZE;
    if (doUnlockedCheck && !IsFieldMoveUnlocked(fieldMove))
        return FALSE;

    move = FieldMove_GetMoveId(fieldMove);
    keyItem = FieldMoveTool_GetKeyItem(fieldMove);

    // 1. Check the party. Field moves with a key item alternative only need a mon
    // that could learn them, the rest still require a mon that knows the move.
    for (u32 i = 0; i < PARTY_SIZE; i++)
    {
        enum Species species = GetMonData(&gParties[B_TRAINER_PLAYER][i], MON_DATA_SPECIES);
        if (!species)
            break;
        if (GetMonData(&gParties[B_TRAINER_PLAYER][i], MON_DATA_IS_EGG))
            continue;

        if (keyItem != ITEM_NONE
          ? CanLearnTeachableMove(species, move)
          : MonKnowsMove(&gParties[B_TRAINER_PLAYER][i], move) == TRUE)
        {
            gSpecialVar_Result = i;
            gSpecialVar_0x8004 = species;
            SetFieldMoveSource(FIELD_MOVE_SOURCE_POKEMON);
            return FALSE;
        }
    }

    // 2. If no Pokemon is found, check for the key item.
    if (keyItem != ITEM_NONE && CheckBagHasItem(keyItem, 1))
    {
        gSpecialVar_Result = PARTY_SIZE + 1; // Special value indicating item use
        SetFieldMoveSource(FIELD_MOVE_SOURCE_ITEM);
    }

    return FALSE;
}
```

**Call sites must pass `TRUE`.** Because the badge checks were moved out of `field_control_avatar.c` and into the scripts, every field move script this branch owns calls `checkfieldmove <FIELD_MOVE>, TRUE`. A call site that omits the argument gets the macro default (`FALSE`) and skips the badge check entirely.

### Party Menu Behaviour

Each field move gets a listing policy from `gFieldMoveTools[]`:

| Policy | Meaning | Applies to |
| --- | --- | --- |
| `FIELD_MOVE_MENU_KNOWN` | Vanilla: listed when the Pokemon knows the move | Everything not named below (the default, since the enum value is 0) |
| `FIELD_MOVE_MENU_LEARNABLE` | Listed when the Pokemon *could learn* it and the badge is obtained | Fly, Flash |
| `FIELD_MOVE_MENU_TOOL_ONLY` | Never listed, the tool replaces it | Cut, Surf, Strength, Rock Smash, Dive, Waterfall |

`FieldMoveTool_GetPartyMenuFieldMoves()` builds the list in two passes:

1. The Pokemon's four move slots, in slot order, skipping `TOOL_ONLY` moves. This is upstream's loop, so with `OW_FIELD_MOVE_TOOLS` off the menu is ordered exactly as upstream orders it.
2. `LEARNABLE` moves the Pokemon does not already know, so a Taillow that knows Fly gets one Fly entry rather than two.

`FieldMove_IsVisible()` still gates both passes, so config-gated moves (Rock Climb, Defog) stay hidden. The result is capped at `MAX_MON_MOVES`, which is also the most upstream can list - `sPartyMenuInternal->actions` only holds 8 entries, and summary, switch, item and cancel claim four of them.

`party_menu.c` itself is now close to upstream:

```c
static void SetPartyMonFieldSelectionActions(struct Pokemon *mons, u8 slotId)
{
    u8 fieldMoves[MAX_MON_MOVES];
    u32 numFieldMoves;

    sPartyMenuInternal->numActions = 0;
    AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, MENU_SUMMARY);

    // Add field moves to action list. Which ones are listed depends on OW_FIELD_MOVE_TOOLS,
    // see gFieldMoveTools in src/field_move_tools.c.
    numFieldMoves = FieldMoveTool_GetPartyMenuFieldMoves(&mons[slotId], fieldMoves);
    for (u32 i = 0; i < numFieldMoves; i++)
        AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, fieldMoves[i] + MENU_FIELD_MOVES);

    ... // unchanged from upstream
}
```

Eggs are handled inside the helper. They never reach it in normal play - `GetPartyMenuActionsType()` routes them to `ACTIONS_SWITCH` - but the test suite calls the helper directly, and pins the behaviour.

### Fly Tool Special Handling

The Fly Tool has two usage contexts:

**From Bag Menu**:
```c
if (gTasks[taskId].data[3] != TRUE)
{
    gBagMenu->newScreenCallback = CB2_OpenFlyMap;
    Task_FadeAndCloseBagMenu(taskId);
}
```

**As Registered Item**:
```c
else
{
    FadeScreen(FADE_TO_BLACK, 0);
    gTasks[taskId].func = Task_OpenRegisteredFly;
}
```

### Adding New Field Move Tools

To add a new field move tool (e.g. for Defog or Rock Climb):

1. **Define constant** in `include/constants/items.h`:
   ```c
   #define ITEM_DEFOG_TOOL 837
   #define ITEMS_COUNT 838
   ```

2. **Add item data** in `src/data/items.h`:
   ```c
   [ITEM_DEFOG_TOOL] =
   {
       .name = ITEM_NAME("Defog Tool"),
       .price = 0,
       .description = COMPOUND_STRING("Clears fog in the area."),
       .importance = 1,
       .pocket = POCKET_KEY_ITEMS,
       .type = ITEM_USE_FIELD,
       .fieldUseFunc = ItemUseOutOfBattle_Defog,
       .iconPic = gItemIcon_QuestionMark,
       .iconPalette = gItemIconPalette_QuestionMark,
   },
   ```

3. **Implement field use function** in `src/item_use.c`:
   ```c
   void ItemUseOutOfBattle_Defog(u8 taskId)
   {
       // Implementation logic
   }
   ```

4. **Add a row to `gFieldMoveTools[]`** in `src/field_move_tools.c`. This is the only place that needs to know the move/item pairing - `checkfieldmove`, the party menu and the bag all read it from here:
   ```c
   [FIELD_MOVE_DEFOG] =
   {
       .keyItem = ITEM_DEFOG_TOOL,
       .partyMenuPolicy = FIELD_MOVE_MENU_TOOL_ONLY,
   },
   ```
   Use `FIELD_MOVE_MENU_LEARNABLE` instead if the move should stay in the party menu for any Pokemon that could learn it, the way Fly and Flash do.

5. **Add prototype** to `include/item_use.h`:
   ```c
   void ItemUseOutOfBattle_Defog(u8 taskId);
   ```

A field move that needs no tool needs no row at all: the table defaults to `ITEM_NONE` and `FIELD_MOVE_MENU_KNOWN`, which is vanilla behaviour.

---

## Testing

### Automated

`test/field_move.c` covers the parts of the feature that can be exercised without the overworld: 24 tests over `checkfieldmove`, `CanUseFly()`, `CanUseFlash()`, the `gFieldMoveInfo` unlock/visibility helpers, and the party menu action list (through the `Test_GetPartyMenuFieldMoves()` hook in `src/party_menu.c`, `#if TESTING` only).

The tests assume `OW_FIELD_MOVE_TOOLS` is `TRUE`, which is the default; with the toggle off the feature tests are expected to fail, since they assert the tool behaviour.

```bash
make check TESTS="test/field_move.c"
```

Note that `TESTS=` matches test *names* by prefix, so the file path form above is the reliable way to run the whole suite.

### Manual

- **Cut**: Approach a cuttable tree, open bag, use Cut Tool. Tree should be cut.
- **Fly**: Use Fly Tool in overworld (must have badge). Region map should open.
- **Surf**: Stand on shore facing water, use Surf Tool. Should mount surfboard/Pokemon.
- **Strength**: Face boulder that requires Strength, use Strength Tool. Should activate.
- **Flash**: Enter dark cave (e.g. Granite Cave), use Flash Tool. Cave should illuminate.
- **Flash outside a cave**: use Flash Tool in the overworld, or in a cave already lit. Should give the "can't use" message rather than flashing.
- **Rock Smash**: Face breakable rock, use Rock Smash Tool. Rock should shatter.
- **Waterfall**: Face waterfall from below, use Waterfall Tool. Should climb up.
- **Dive**: On diveable water tile, use Dive Tool. Should dive underwater.
- **Badge Requirements**: Test all moves without badges. Should display "cannot use" message.
- **Party Menu**: Open party menu. Verify Cut/Surf/Strength/Rock Smash/Waterfall/Dive do NOT appear.
- **Party Menu Fly/Flash**: Have Pokemon that can learn Fly/Flash (with badge). Options should appear.
- **Text Validation**: Use tools vs Pokemon. Verify text shows correct source.
- **Registered Items**: Register Fly Tool. Use on field. Should open map directly.
- **Priority**: Have both Pokemon and item. System should prefer Pokemon - including when the tool is the thing you used from the bag, which prompts for the Pokemon instead.
- **Secret Power**: Stand at a secret base spot with a Pokemon that *could* learn Secret Power but does not know it. Should refuse, as in vanilla.

---

## Credits

- [psf](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves): initial qol-field-moves branch
- [cawtds](https://github.com/rh-hideout/pokeemerald-expansion/pull/6660): field move refactor
- [fisham33](https://github.com/fisham33): this feature branch