This guide documents the modern quality-of-life field move system that allows players to use field moves through key items or from their party Pokemon being able to learn the move, instead of the party Pokemon knowing the HM move directly.

Credits:
- [psf](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves): initial qol-field-moves branch
- [cawtds](https://github.com/rh-hideout/pokeemerald-expansion/pull/6660): field move refactor
- [fisham33](https://github.com/fisham33): this feature branch


---
## Installation
Either pull this branch directly:
```
  git pull https://github.com/fisham-org/pokeemerald-expansion-features.git refs/heads/feature/modern-qol-field-moves
```

Or add this repo as a remote, pull the branch, then (optionally) delete the remote:
```
  git remote add fisham-org https://github.com/fisham-org/pokeemerald-expansion-features
  git pull fisham-org feature/modern-qol-field-moves
```

---

## Overview

This feature modernizes the field move system by:
- allowing Pokemon who can learn an HM move to use it once it has been unlocked (i.e. by receiving a gym badge as defined in `field_move.c`).
- introducing key items that allow players to use field moves (Cut, Fly, Surf, Strength, Flash, Rock Smash, Waterfall, and Dive) without needing Pokemon that know these moves.

This provides a quality-of-life improvement similar to modern Pokemon games, reducing the need for "HM slaves" in your party while maintaining badge requirements.

https://github.com/user-attachments/assets/576bf38e-5397-46fe-b1b6-661f77715320

https://github.com/user-attachments/assets/0d32b5ff-8b6d-4fc2-8513-02dc349d5a6c

---

### Features
Players can use field moves through key items (e.g., ITEM_CUT_TOOL, ITEM_SURF_TOOL) without requiring Pokemon to know Cut, Surf, etc. The system automatically checks for both Pokemon with the move and the corresponding key item, prioritizing Pokemon if available.

- Use field moves via key items instead of needing Pokemon to learn moves
- Have your party Pokemon use HM moves they can learn, without needing them to learn them
- Eight field move tools covering all traditional HM moves
- Badge/unlock requirements still enforced for game progression
- Dynamic text showing whether Pokemon or item was used
- Party menu streamlined by removing redundant field move options (i.e. only Fly and Flash are available in the Pokemon menu)
- Backwards compatible with Pokemon-based field move usage

---

## What Changed and Why

### Constants & Data Structure

1. **New Item Constants** (include/constants/items.h):
   - ITEM_CUT_TOOL (829)
   - ITEM_FLY_TOOL (830)
   - ITEM_SURF_TOOL (831)
   - ITEM_STRENGTH_TOOL (832)
   - ITEM_FLASH_TOOL (833)
   - ITEM_ROCK_SMASH_TOOL (834)
   - ITEM_WATERFALL_TOOL (835)
   - ITEM_DIVE_TOOL (836)

2. **Field Move Source Tracking** (include/field_move.h):
   - New enum values: FIELD_MOVE_SOURCE_POKEMON, FIELD_MOVE_SOURCE_ITEM
   - Tracks whether field move was activated via Pokemon or item

3. **No Save Data Changes**: Feature adds no new flags or save block modifications

---

### Core Functionality

**New Functions** in `src/field_move.c`:

Key functions:
- `SetFieldMoveSource()`: Sets whether move used via Pokemon or item
- `GetFieldMoveSource()`: Retrieves current field move source type
- `CanUseFly()`: Checks party for Fly-capable Pokemon or Fly Tool
- `CanUseFlash()`: Checks party for Flash-capable Pokemon or Flash Tool
- `FieldCallback_Surf()`: Initializes surf script when triggered by item

**Modified**: `src/item_use.c` (202 new lines)

Key functions:
- `ItemUseOutOfBattle_Cut()`: Handles Cut Tool usage on field
- `ItemUseOutOfBattle_Fly()`: Handles Fly Tool, opens region map
- `ItemUseOutOfBattle_Surf()`: Initiates surfing via Surf Tool
- `ItemUseOutOfBattle_Strength()`: Activates Strength for boulder pushing
- `ItemUseOutOfBattle_Flash()`: Illuminates dark caves with Flash Tool
- `ItemUseOutOfBattle_RockSmash()`: Breaks rocks with Rock Smash Tool
- `ItemUseOutOfBattle_Waterfall()`: Climbs waterfalls with Waterfall Tool
- `ItemUseOutOfBattle_Dive()`: Dives underwater with Dive Tool
- `ItemUseOnFieldCB_CutItem()`: Callback after Cut Tool is used
- `ItemUseOnFieldCB_Surf()`: Callback after Surf Tool is used
- `Task_OpenRegisteredFly()`: Task for registered Fly Tool item

**Modified**: `src/scrcmd.c` (75+ lines changed)

Key functions:
- `GetKeyItemForFieldMove()`: Maps move ID to corresponding key item
- `ScrCmd_checkfieldmove()`: Enhanced to check Pokemon AND items for field moves

**Modified**: `src/party_menu.c` (52+ lines changed)

Key functions:
- `SetPartyMonFieldSelectionActions()`: Updated logic excludes 6 HMs from menu
- `SetUpFieldMove_Surf()`: Removed Pokemon check, now item-based
- `SetUpFieldMove_Fly()`: Added CanUseFly() check for Pokemon/item

---

### Field Interaction

**Modified**: `src/field_control_avatar.c` (20 lines)

Updates player interaction checks to support item-based field moves.

**Modified**: `src/field_effect.c` (20 lines)

Adjusts field effect handling for modern field move system.

**Modified**: `src/fldeff_flash.c` (5 lines)

Integrates Flash Tool into cave illumination system.

---

### Event Scripts

**Modified**: `data/event_scripts.s` (10 lines)

Adds field move script event references.

**Modified**: `data/scripts/field_move_scripts.inc` (731 lines restructured)

Extensive refactoring of field move scripts to handle both Pokemon and item sources. Scripts now check field move source and display appropriate text.

**Modified**: `data/scripts/flash.inc` (34 lines)

Updated Flash activation script to support item usage.

**Modified**: `data/scripts/surf.inc` (40 lines)

Refactored Surf script to differentiate between Pokemon-assisted and item-assisted surfing.

**Modified**: `include/event_scripts.h` (1 line)

Added EventScript_UseSurf declaration for external script access.

---

### Item Definitions

**Modified**: `src/data/items.h` (128 new lines)

Defines all eight field move tools. Note that you may want to change the following properties:
- **Icons**: Currently using QuestionMark placeholder graphics
- **Descriptions**: Placeholder text (to be customized)

Each tool has a dedicated `fieldUseFunc` that triggers the appropriate field move logic.

---

### Header Updates

**Modified**: `include/field_move.h` (10 new lines)

Declares field move source enum and new function prototypes.

**Modified**: `include/item_use.h` (12 new lines)

Adds prototypes for all eight field move tool functions.

**Modified**: `include/constants/items.h` (11 lines)

Defines constants for the eight new field move tools.

---

## Technical Details

### Built upon `field_move.c` updates
The field move refactor vastly simplified how developers can interact with field moves in pokeemerald-expansion, while distancing the codebase from less recent feature branches. This feature branch can enable or disable field moves (HMs and other field moves e.g. Dig, Secret Power) in a vastly simplified approach:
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

This allows event scripts to display context-appropriate dialogue (e.g., "{POKEMON} helped you SURF!" vs "You used the SURF TOOL!").

### Item-Based Field Move Activation

When a field move tool is used, the following process occurs:

1. **Badge Check**: System verifies player has the required badge/unlock
2. **Context Check**: Validates the field move can be used in current location
3. **Source Assignment**: Sets `sFieldMoveSource = FIELD_MOVE_SOURCE_ITEM`
4. **Script Execution**: Runs the appropriate field move event script
5. **Text Display**: Shows item-based dialogue based on source

Example for Cut:

```c
void ItemUseOutOfBattle_Cut(u8 taskId)
{
    if (CheckObjectGraphicsInFrontOfPlayer(OBJ_EVENT_GFX_CUTTABLE_TREE))
    {
        sItemUseOnFieldCB = ItemUseOnFieldCB_CutItem;
        SetUpItemUseOnFieldCallback(taskId);
    }
    else
        DisplayDadsAdviceCannotUseItemMessage(taskId, gTasks[taskId].tUsingRegisteredKeyItem);
}

static void ItemUseOnFieldCB_CutItem(u8 taskId)
{
    LockPlayerFieldControls();
    ScriptContext_SetupScript(FieldMove_EventScript_Cut);
    DestroyTask(taskId);
}
```

### Pokemon vs Item Priority

The `ScrCmd_checkfieldmove` function implements a priority system:

1. **First Priority**: Check all party Pokemon for ability to use the move
2. **Second Priority**: If no Pokemon found, check for the corresponding key item
3. **Result**: Returns party slot index if Pokemon found, or PARTY_SIZE + 1 if item found

```c
bool8 ScrCmd_checkfieldmove(struct ScriptContext *ctx)
{
    enum FieldMove fieldMove = ScriptReadByte(ctx);
    u16 move = FieldMove_GetMoveId(fieldMove);
    u16 keyItem = GetKeyItemForFieldMove(move);
    u32 i;

    // Check for party Pokemon that can learn the move
    for (i = 0; i < gPlayerPartyCount; i++)
    {
        if (!GetMonData(&gPlayerParty[i], MON_DATA_IS_EGG))
        {
            u16 species = GetMonData(&gPlayerParty[i], MON_DATA_SPECIES);
            if (CanLearnTeachableMove(species, move))
            {
                if (IsFieldMoveUnlocked(fieldMove))
                {
                    gSpecialVar_Result = i; // Party slot
                    SetFieldMoveSource(FIELD_MOVE_SOURCE_POKEMON);
                    return FALSE;
                }
                gSpecialVar_Result = PARTY_SIZE;
                return FALSE;
            }
        }
    }

    // Check for key item
    if (keyItem != ITEM_NONE && CheckBagHasItem(keyItem, 1))
    {
        if (IsFieldMoveUnlocked(fieldMove))
        {
            gSpecialVar_Result = PARTY_SIZE + 1; // Item indicator
            SetFieldMoveSource(FIELD_MOVE_SOURCE_ITEM);
            return FALSE;
        }
    }

    gSpecialVar_Result = PARTY_SIZE;
    return FALSE;
}
```

### Party Menu Behavior

The party menu now categorizes field moves into three groups:

1. **Fly & Flash**: Remain accessible if a party Pokemon can learn them (not know them)
2. **Six HMs** (Cut, Surf, Strength, Rock Smash, Waterfall, Dive): Removed from party menu
3. **Other Field Moves** (Dig, Soft-Boiled, etc.): Work as before, require Pokemon to know them

```c
static void SetPartyMonFieldSelectionActions(struct Pokemon *mons, u8 slotId)
{
    u16 species = GetMonData(&mons[slotId], MON_DATA_SPECIES);
    if (!GetMonData(&mons[slotId], MON_DATA_IS_EGG))
    {
        for (i = 0; i < FIELD_MOVES_COUNT; i++)
        {
            u16 moveId = FieldMove_GetMoveId(i);

            // Fly and Flash: Show if Pokemon can learn them
            if (moveId == MOVE_FLY || moveId == MOVE_FLASH)
            {
                if (IsFieldMoveUnlocked(i) && CanLearnTeachableMove(species, moveId))
                {
                    AppendToList(sPartyMenuInternal->actions,
                                 &sPartyMenuInternal->numActions,
                                 i + MENU_FIELD_MOVES);
                }
            }
            // Six HMs: Excluded from menu
            else if (moveId == MOVE_CUT || moveId == MOVE_SURF || moveId == MOVE_STRENGTH
                  || moveId == MOVE_ROCK_SMASH || moveId == MOVE_DIVE || moveId == MOVE_WATERFALL)
            {
                // Intentionally empty - removes from menu
            }
            // Other field moves: Original behavior
            else
            {
                for (j = 0; j < MAX_MON_MOVES; j++)
                {
                    if (GetMonData(&mons[slotId], MON_DATA_MOVE1 + j) == moveId)
                    {
                        AppendToList(sPartyMenuInternal->actions,
                                     &sPartyMenuInternal->numActions,
                                     i + MENU_FIELD_MOVES);
                        break;
                    }
                }
            }
        }
    }
}
```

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

To add a new field move tool (e.g., for Defog or Rock Climb):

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

4. **Update GetKeyItemForFieldMove()** in `src/scrcmd.c`:
   ```c
   case MOVE_DEFOG:
       return ITEM_DEFOG_TOOL;
   ```

5. **Add prototype** to `include/item_use.h`:
   ```c
   void ItemUseOutOfBattle_Defog(u8 taskId);
   ```

---

## Testing

- **Cut**: Approach a cuttable tree, open bag, use Cut Tool. Tree should be cut.
- **Fly**: Use Fly Tool in overworld (must have badge). Region map should open.
- **Surf**: Stand on shore facing water, use Surf Tool. Should mount surfboard/Pokemon.
- **Strength**: Face boulder that requires Strength, use Strength Tool. Should activate.
- **Flash**: Enter dark cave (e.g., Granite Cave), use Flash Tool. Cave should illuminate.
- **Rock Smash**: Face breakable rock, use Rock Smash Tool. Rock should shatter.
- **Waterfall**: Face waterfall from below, use Waterfall Tool. Should climb up.
- **Dive**: On diveable water tile, use Dive Tool. Should dive underwater.
- **Badge Requirements**: Test all moves without badges. Should display "cannot use" message.
- **Party Menu**: Open party menu. Verify Cut/Surf/Strength/Rock Smash/Waterfall/Dive do NOT appear.
- **Party Menu Fly/Flash**: Have Pokemon that can learn Fly/Flash (with badge). Options should appear.
- **Text Validation**: Use tools vs Pokemon. Verify text shows correct source.
- **Registered Items**: Register Fly Tool. Use on field. Should open map directly.
- **Priority**: Have both Pokemon and item. System should prefer Pokemon.

---

## ROM Impact

**ROM Size**: n/a

**RAM Impact**: n/a

**Save Data**: n/a

---

## Credits

- [psf](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves): initial qol-field-moves branch
- [cawtds](https://github.com/rh-hideout/pokeemerald-expansion/pull/6660): field move refactor
- [fisham33](https://github.com/fisham33): this feature branch
