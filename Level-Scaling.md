# Level Scaling System
This guide documents my complete intelligent level scaling system for pokeemerald-expansion, enabling dynamic trainer and wild Pokémon level adjustment for non-linear gameplay.

**Credits:** fisham33

Note: While the foundations of this branch had minimal AI use, as the use cases became more complex, I lent far more on Claude to build & test the branch. I do use this branch in my personal projects, and it is frequently tested.

---

## Overview

A flexible, opt-out level scaling system that automatically adjusts trainer and wild Pokémon levels, held items, moves, EVs and party sizes based on player progression, while managing evolution stages to prevent illegal Pokémon appearances.

---

### Features
- **5 scaling modes**: None, Level Cap, Party Average, Party Highest, Party Lowest
- **Trainer opt-out system**: All trainers scaled by default, override specific trainers
- **Wild Pokémon scaling**: Independent configuration with same flexibility as trainers
- **Level augmentation**: Add/subtract levels from calculated base (±127 range)
- **% level variation**: Randomize levels within a configured percentage (auto-scales with level)
- **Min/Max clamping**: Enforce level boundaries per trainer or globally
- **Evolution management**: Auto-devolve Pokémon when level too low for evolution
- **Evolution overrides**: Manual overrides for trade/stone/friendship/special evolutions
- **Ability remapping**: A devolved mon keeps the it's original *ability slot*, not an ability the new species can't have
- **EV scaling (opt-in)**: Scale defined EVs proportionally to scaled level (10/level, cap 510)
- **Moveset filter (opt-in)**: Drop trainer moves that aren't legal for the scaled species/level; refill from learnset
- **Move progression tiers**: Tier-bucket gate (Default / Mid / Late / Endgame) for non-natural moves, covering every move in the game
- **Item progression tiers**: Tier-bucket gate strips over-tier held items at low scaled levels (opt-in `.scaleItems`)
- **Party-size scaling**: Caps how many mons a trainer fields based on player party size or a player avg-level threshold table (per-trainer `.partySizeMode`, global `B_TRAINER_PARTY_SIZE_MODE`)
- **Party-size drop order**: When the cap reduces a team, choose which mons are dropped — keep highest/lowest BST (evaluated on the *final* post-devolution species), random, or declaration order (per-trainer `.partySizeSort`, global `B_TRAINER_PARTY_SIZE_SORT`)
- **Prize money follows the scaled team**: Payout is derived from the level the trainer's last mon was actually built at, not the static party definition
- **Performance optimized**: Party level calculations cached per mode and per `excludeFainted` variant
- **Exclude fainted**: Option to exclude fainted Pokémon from party calculations
- **Automated test suite**: 38 tests in `test/level_scaling.c` covering each subsystem
- **Zero save data**: No save block modifications required

---

## What Changed and Why

### Constants & Configuration

**New Config File:** `include/config/level_scaling.h`

Master toggles:
```c
#define B_LEVEL_SCALING_ENABLED         TRUE  // Enable entire system
```

Trainer defaults (apply to all trainers unless overridden). The values below are what the branch currently ships — treat them as a starting point, not a recommendation:
```c
#define B_TRAINER_SCALING_ENABLED             TRUE
#define B_TRAINER_SCALING_DEFAULT_MODE        LEVEL_SCALING_PARTY_AVG
#define B_TRAINER_SCALING_LEVEL_AUGMENT       2     // ±127 levels
#define B_TRAINER_SCALING_LEVEL_VARIATION_PCT 10    // Random reduction as % of base level (0–100)
#define B_TRAINER_SCALING_MIN_LEVEL           0     // 0 = no minimum
#define B_TRAINER_SCALING_MAX_LEVEL           0     // 0 = no maximum
#define B_TRAINER_SCALING_MANAGE_EVOLUTIONS   TRUE
#define B_TRAINER_SCALING_EXCLUDE_FAINTED     FALSE
#define B_TRAINER_SCALING_SCALE_EVS           FALSE // Opt-in: scale defined EVs to scaled level
#define B_TRAINER_SCALING_SCALE_MOVES         FALSE // Opt-in: filter trainer moves by legality at scaled level
#define B_TRAINER_SCALING_SCALE_ITEMS         FALSE // Opt-in: strip held items above allowed tier at scaled level
```

Setting `B_TRAINER_SCALING_DEFAULT_MODE` to `LEVEL_SCALING_NONE` flips the whole system from opt-out to opt-in: only trainers listed in `level_scaling_rules.h` are scaled.

Shared progression tier thresholds (used by move scaling, item scaling, and BST filtering):
```c
#define B_SCALING_TIER_MID_MIN_LEVEL        20
#define B_SCALING_TIER_LATE_MIN_LEVEL       40
#define B_SCALING_TIER_ENDGAME_MIN_LEVEL    100
```

Party-size scaling (caps trainer party count):
```c
#define B_TRAINER_PARTY_SIZE_MODE  PARTY_SIZE_SCALING_NONE
//   PARTY_SIZE_SCALING_NONE             - no cap (full team)
//   PARTY_SIZE_SCALING_BY_PLAYER_SIZE   - cap to player's current party size
//   PARTY_SIZE_SCALING_BY_PLAYER_LEVEL  - cap via avg-level threshold table
```
Per-trainer override: set `.partySizeMode` in `level_scaling_rules.h` (0 / `PARTY_SIZE_SCALING_INHERIT` falls back to the global default). The avg-level table lives in `src/data/level_scaling_party_size_tiers.h` and is walked top→bottom, first matching row wins:
```c
const struct PartySizeTier gPartySizeScalingTiers[] = {
    { .maxAvgLevel = 15,  .maxPartySize = 3 },
    { .maxAvgLevel = 25,  .maxPartySize = 4 },
    { .maxAvgLevel = 40,  .maxPartySize = 5 },
    { .maxAvgLevel = 50,  .maxPartySize = 6 },
};
```
When the cap reduces a team, `B_TRAINER_PARTY_SIZE_SORT` (per-trainer `.partySizeSort`, 0 = inherit) decides which mons are dropped: `PARTY_SIZE_SORT_NONE` (drop the tail / pool order), `PARTY_SIZE_SORT_KEEP_HIGHEST_BST` (drop lowest BST), `PARTY_SIZE_SORT_KEEP_LOWEST_BST` (drop highest BST), or `PARTY_SIZE_SORT_RANDOM`. BST is computed *after* level scaling and devolution, so e.g. a Heracross devolved to a low-level form is ranked on the devolved form's stats, not Heracross's.

**Pool interaction:** the full intended team is always drawn from the pool first (`DoTrainerPartyPool` still sees the trainer's real party size), then filtered and trimmed. This is a deliberate override of pool selection: the pool decides *which* mons are candidates, level scaling decides which of those are fielded.

BST ceilings per tier filter mons *before* the sort-based trim — any mon whose post-scale BST exceeds the ceiling is dropped regardless of sort mode:
```c
#define B_SCALING_BST_BELOW_MID         400   // level < MID threshold
#define B_SCALING_BST_MID               540   // level MID–LATE
#define B_SCALING_BST_LATE              999   // level LATE–ENDGAME (no limit)
#define B_SCALING_BST_ABOVE_ENDGAME     999   // level ENDGAME+ (no limit)
```

If the BST filter would empty the team entirely, the single lowest-BST mon is kept as a floor — a trainer always fields at least one Pokémon.

Ace mon exemption: mons tagged `MON_POOL_TAG_ACE` bypass both the BST ceiling filter and the party-size trim when this is TRUE:
```c
#define B_TRAINER_PARTY_ACE_EXEMPT      TRUE
```
Note that surviving ace mons are moved to the **front** of the generated party, ahead of the non-ace remainder, so slot order after a trim is aces-then-rest rather than pool order.

Held-item tiers are curated in `src/data/item_progression_tiers.h` (sparse `gItemProgressionTier[ITEMS_COUNT]`, ~144 entries; unlisted items default to `ITEM_TIER_DEFAULT` and are never stripped). When a held item's tier exceeds the scaled level's allowance, the item is set to `ITEM_NONE`. A trainer is never given *more* mons than its defined party — the cap only reduces.

Wild Pokémon defaults:
```c
#define B_WILD_SCALING_ENABLED              TRUE
#define B_WILD_SCALING_DEFAULT_MODE         LEVEL_SCALING_PARTY_AVG
#define B_WILD_SCALING_LEVEL_AUGMENT        -8
#define B_WILD_SCALING_LEVEL_VARIATION_PCT  15      // Random reduction as % of base level
#define B_WILD_SCALING_MIN_LEVEL            0
#define B_WILD_SCALING_MAX_LEVEL            0
#define B_WILD_SCALING_MANAGE_EVOLUTIONS    TRUE
#define B_WILD_SCALING_EXCLUDE_FAINTED      FALSE
```

Evolution system:
```c
#define B_SCALING_USE_OVERRIDES         TRUE  // Enable evolution overrides
#define B_SCALING_DEBUG_PRINT           TRUE  // Reserved; no debug output is emitted yet
```

> `B_SCALING_DEBUG_PRINT` is currently a placeholder - `CalculateScaledLevel` has the guarded block but no print call inside it. Flipping it changes nothing.

`include/constants/global.h` includes `config/level_scaling.h` alongside the other config headers, so the toggles are visible everywhere (including `include/config/test.h`, which overrides them for test builds — see [Testing](#testing)).

**New Header:** `include/level_scaling.h`

Scaling modes enum:
```c
enum LevelScalingMode {
    LEVEL_SCALING_NONE,                    // Vanilla behavior
    LEVEL_SCALING_TO_LEVEL_CAP,            // Scale to current level cap (from caps.h)
    LEVEL_SCALING_PARTY_AVG,               // Player's average party level
    LEVEL_SCALING_PARTY_HIGHEST,           // Player's highest level
    LEVEL_SCALING_PARTY_LOWEST,            // Player's lowest level
};
```

> **Removed:** `LEVEL_SCALING_PARTY_OR_PC_HIGHEST`. Scanning all PC boxes was expensive and made the scaled level depend on storage the player never battles with. The commented-out `TRAINER_WALLACE` example in `level_scaling_rules.h` still references it and is dead text.

Configuration structure:
```c
struct LevelScalingConfig {
    u8 mode;                    // enum LevelScalingMode
    s8 levelAugmentAdd;         // Add/subtract from base (-128 to +127)
    u8 levelVariationPct;       // Random reduction as % of base level (0 = none, 10 = up to 10%)
    u8 minLevel;                // Minimum level (0 = no minimum)
    u8 maxLevel;                // Maximum level (0 = no maximum)
    bool8 manageEvolutions;     // Auto-devolve if needed
    bool8 excludeFainted;       // Exclude fainted from party calcs
    bool8 scaleEVs;             // Scale defined EVs proportionally to scaled level
    bool8 scaleMoves;           // Filter trainer moves; refill empty slots from learnset
    bool8 scaleItems;           // Strip held items above the allowed tier at scaled level
    u8 partySizeMode;           // enum PartySizeScalingMode (INHERIT = use global default)
    u8 partySizeSort;           // enum PartySizeSortMode (INHERIT = use global default)
};
```

Move progression tier (gates non-natural moves on a scaled-down mon):
```c
enum MoveProgressionTier {
    MOVE_TIER_DEFAULT = 0,  // Always allowed (no gate)
    MOVE_TIER_MID,          // >= B_SCALING_TIER_MID_MIN_LEVEL
    MOVE_TIER_LATE,         // >= B_SCALING_TIER_LATE_MIN_LEVEL
    MOVE_TIER_ENDGAME,      // >= B_SCALING_TIER_ENDGAME_MIN_LEVEL
};
```

Item progression tier (gates held items on a scaled-down mon) mirrors it exactly: `ITEM_TIER_DEFAULT` / `MID` / `LATE` / `ENDGAME`, sharing the same `B_SCALING_TIER_*_MIN_LEVEL` thresholds.

Party-size enums (both use `INHERIT = 0` so an unspecified per-trainer field falls through to the global default):
```c
enum PartySizeScalingMode {
    PARTY_SIZE_SCALING_INHERIT = 0,
    PARTY_SIZE_SCALING_NONE,
    PARTY_SIZE_SCALING_BY_PLAYER_SIZE,
    PARTY_SIZE_SCALING_BY_PLAYER_LEVEL,
};

enum PartySizeSortMode {
    PARTY_SIZE_SORT_INHERIT = 0,
    PARTY_SIZE_SORT_NONE,
    PARTY_SIZE_SORT_KEEP_HIGHEST_BST,
    PARTY_SIZE_SORT_KEEP_LOWEST_BST,
    PARTY_SIZE_SORT_RANDOM,
};
```

Helper macros for quick configs:
```c
LEVEL_SCALING_CONFIG_NONE           // Explicit opt-out
LEVEL_SCALING_CONFIG_LEVEL_CAP      // Scale to level cap
LEVEL_SCALING_CONFIG_PARTY_AVG      // Scale to party average
LEVEL_SCALING_CONFIG_PARTY_HIGHEST  // Scale to party highest
```

Evolution override structure:
```c
struct EvolutionOverride {
    u16 species;         // Species requiring override
    u8 minimumLevel;     // Minimum level allowed
    u8 padding;
};
```

---

### Core Functionality

**New:** `src/level_scaling.c`

Level calculation:
- `CalculatePlayerPartyBaseLevel()` - Base level from the player's party, per mode (cached)
- `CalculateScaledLevel()` - Applies augmentation, % variation, and clamping to base level
- `GetTrainerLevelScalingConfig()` - Returns config for trainer, defaults to global config
- `InvalidatePartyLevelCache()` - Clears cached party levels

Evolution management:
- `ValidateSpeciesForLevel()` - Devolves species if level too low for evolution
- `GetEvolutionOverride()` - Retrieves manual override for trade/stone/friendship evolutions
- `GetScaledTrainerAbility()` - Remaps a trainer-defined ability onto a devolved species
- (internal) `GetEvolutionLevelForSpecies()`, `IsSpeciesLegalAtLevel()`

Wild encounters:
- `CalculateWildScaledLevel()` - Calculates wild Pokémon level from the wild config
- `CalculateWildScaledSpecies()` - Devolves wild Pokémon if needed

Trainer party post-processing:
- `TryApplyScaledTrainerEVs()` - When `.scaleEVs`, scales EVs to `min(level*10, 510)` budget
- `IsMovePermittedAtLevel()` - Tier-gate predicate for trainer-defined moves
- `MaybeFilterTrainerMoves()` - When `.scaleMoves`, filters illegal moves and tops up from learnset
- `IsItemPermittedAtLevel()` - Tier-gate predicate for held items
- `MaybeStripTrainerItem()` - When `.scaleItems`, clears an over-tier held item
- `GetScaledTrainerPartySize()` - Resolves the party-size cap for a trainer
- `SelectScaledTrainerParty()` - BST filter + party-size trim, reordering the parallel arrays in step

> The branch no longer carries its own `GetPreEvolution()`; it uses upstream's `GetSpeciesPreEvolution()`. `GetEvolutionLevelForSpecies()` guards its scan with `IsSpeciesEnabled(i)` so disabled species families are skipped.

**New:** `src/data/level_scaling_rules.h`
- Per-trainer configuration overrides using designated initializers
- Sparse array indexed by TRAINER_ID
- Ships with six live test configs (Roxanne/Brawly/Wattson/Flannery/Norman/Winona) plus a large commented block of worked examples

**New:** `src/data/level_scaling_evolution_overrides.h`
- 58 evolution overrides for non-level-based evolutions
- Trade evolutions (Gengar, Alakazam, Machamp, Golem, Steelix...)
- Stone evolutions (Ninetales, Arcanine, Clefable...)
- Friendship evolutions (Crobat, Blissey...)
- Special evolutions (Milotic, Sylveon...)

**New:** `src/data/move_progression_tiers.h`
- `gMoveProgressionTier[MOVES_COUNT_ALL]`, now a **complete** table: all 934 moves are classified (314 Default, 333 Mid, 287 Late; no move currently uses Endgame)
- Anything not listed still defaults to `MOVE_TIER_DEFAULT` (no gate)
- Used by `IsMovePermittedAtLevel` and the moveset filter
- A move in the species' own level-up learnset at ≤ scaledLevel always passes, so tiers only ever matter for trainer-defined moves

**New:** `src/data/item_progression_tiers.h`
- `gItemProgressionTier[ITEMS_COUNT]`, ~144 curated entries (25 Default, 108 Mid, 11 Late)
- Basic berries and type-boost items deliberately sit at Default so they're never stripped

**New:** `src/data/level_scaling_party_size_tiers.h`
- `gPartySizeScalingTiers[]` avg-level → max party size table

---

### Battle System

**Modified:** `src/battle_setup.c`

> The integration point moved from `src/battle_main.c` to `src/battle_setup.c` when upstream relocated trainer party creation. Anything that still says `battle_main.c` in older notes is stale.

Integration point is `CreateNPCTrainerPartyFromTrainer()`, which now takes a `trainerId` so the per-trainer config can be looked up. The function carries a `MERGE NOTE` comment explaining the divergence from upstream, so keep the scaling block and the extra parameter when resolving future merge conflicts.

The flow inside the function:

```c
// 1. Pool draw is unchanged - full intended team
DoTrainerPartyPool(trainer, monIndices, monsCount, gBattleTypeFlags);

// 2. Precompute each drawn mon's final level/species ONCE. CalculateScaledLevel
//    consumes RNG, so recomputing later would desync from what BST selection saw.
InvalidatePartyLevelCache();
for (i = 0; i < fullCount; i++)
{
    scaledLevels[i]  = CalculateScaledLevel(scalingConfig, trainerMon->lvl);
    scaledSpecies[i] = ValidateSpeciesForLevel(trainerMon->species, scaledLevels[i],
                                               scalingConfig->manageEvolutions);
}

// 3. BST filter + party-size trim, compacting the three parallel arrays together
monsCount = SelectScaledTrainerParty(trainer, trainerId, monIndices,
                                     scaledLevels, scaledSpecies, fullCount);

// 4. Generate from a COPY of the TrainerMon with scaled fields, then post-process
struct TrainerMon scaledMon = trainer->party[monIndex];
scaledMon.ability = GetScaledTrainerAbility(scaledMon.species, scaledSpecies[i], scaledMon.ability);
scaledMon.lvl     = scaledLevels[i];
scaledMon.species = scaledSpecies[i];
GenerateMonFromTrainerMon(&party[i], &scaledMon, trainerGen);
MaybeStripTrainerItem(&party[i], trainerId, scaledMon.lvl);
MaybeFilterTrainerMoves(&party[i], trainerId, scaledMon.species, scaledMon.lvl);
if (scaledMon.ev != NULL && TryApplyScaledTrainerEVs(&party[i], scaledMon.ev, trainerId, scaledMon.lvl))
    CalculateMonStats(&party[i]);
```

The whole block is guarded by `#if B_LEVEL_SCALING_ENABLED && B_TRAINER_SCALING_ENABLED`; the `#else` branch is upstream's single `GenerateMonFromTrainerMon` call.

**Modified:** `include/battle_setup.h`
- `CreateNPCTrainerPartyFromTrainer(struct Pokemon *party, const struct Trainer *trainer, u16 trainerId)`

**Modified:** `src/debug.c`
- Debug battle / party call sites pass the real trainer id where one exists, `TRAINER_NONE` for the synthetic debug trainers

**Modified:** `test/battle/trainer_control.c`
- All 19 `CreateNPCTrainerPartyFromTrainer` call sites updated with the id

---

### Prize Money

**Modified:** `src/battle_script_commands.c`

Prize money was computed from the *static* `TrainerMon.lvl` of the last party member, so a trainer scaled down to level 5 still paid out as if at their authored level.

`GetTrainerMoneyToGive` now takes a `partySlot` and reads the level off the Pokémon that was actually built:

```c
static u32 GetTrainerMoneyToGive(u16 trainerId, u8 partySlot)
{
    ...
    u8 partyCount = gPartiesCount[partySlot];
    lastMonLevel = partyCount > 0
        ? GetMonData(&gParties[partySlot][partyCount - 1], MON_DATA_LEVEL)
        : party[GetTrainerPartySizeFromId(trainerId) - 1].lvl;   // fallback
    ...
}
```

Call sites in `Cmd_getmoneyreward` pass `B_TRAINER_OPPONENT_A` / `..._B`. The `TRAINER_SECRET_BASE` branch is untouched — it derives its own level. The change is self-contained: `GetTrainerMoneyToGive` is file-local `static` with only those two callers.

---

### Wild Encounters

**Modified:** `src/wild_encounter.c`

Integration in `CreateWildMon()`:
```c
#if B_LEVEL_SCALING_ENABLED && B_WILD_SCALING_ENABLED
    // The party may have changed since whatever last warmed the cache, and
    // nothing else invalidates it outside trainer battle setup.
    InvalidatePartyLevelCache();
    level = CalculateWildScaledLevel(species, level);
    species = CalculateWildScaledSpecies(species, level);
#endif
```

- Added `#include "level_scaling.h"`
- Scaling applied before `ZeroEnemyPartyMons()`
- Species validation happens after level calculation
- Works for all encounter types (grass, fishing, surfing, rock smash, etc.)
- The explicit cache invalidation matters: unlike trainer battles, nothing else clears the cache on the overworld path, so a stale party average would otherwise persist across encounters

---

### Debug Scripts

**New:** `data/scripts/debug.inc`

Accessible via Debug Menu → Scripts:

**Script 1:** Quick Party Setup
- Creates test party: Lucario 60, Dragonite 10, Metagross 20, Garchomp 30, Salamence 40, Tyranitar 50
- Perfect IVs, competitive EVs, competitive movesets
- Sets all 8 badges (level cap = 70)
- Party average = 35, lowest = 10, highest = 60

**Scripts 2-7:** Scaling Tests (each is a `trainerbattle_no_intro` with before/after explanatory msgboxes)

| Script | Test | Trainer | Config |
|---|---|---|---|
| 2 | Test 1 | `TRAINER_ROXANNE_1` | Scale to level cap |
| 3 | Test 2 | `TRAINER_BRAWLY_1` | Party average + 3, excludeFainted |
| 4 | Test 3 | `TRAINER_WATTSON_1` | Party highest, 10% variation |
| 5 | Test 4 | `TRAINER_FLANNERY_1` | Party lowest + 5, **+ scaleEVs + scaleMoves** |
| 6 | Test 5 | `TRAINER_NORMAN_1` | Party highest + 2, 10% variation, clamped 25–50 |
| 7 | Test 6 | `TRAINER_WINONA_1` | Level cap − 20 (evolution management) |

---

## Technical Details

### Opt-Out System

**How it works:**

1. Default configuration defined in `config/level_scaling.h` applies to ALL trainers
2. Trainers in `level_scaling_rules.h` override the default
3. Undefined trainers use default config (opt-out behavior)
4. Explicit `LEVEL_SCALING_CONFIG_NONE` opts out specific trainers

**Implementation:**

The `gTrainerLevelScalingRules[]` array is zero-initialized for undefined indices. The system distinguishes between:
- **Undefined entry** (all zeros) → Use default config
- **Explicit opt-out** (mode=NONE with non-zero marker) → Don't scale

`LEVEL_SCALING_CONFIG_NONE` sets `.levelAugmentAdd = 1` purely as that marker. `GetTrainerLevelScalingConfig` checks every other field for non-zero, so any new field added to `LevelScalingConfig` must also be added to that check:

```c
if (config->mode == LEVEL_SCALING_NONE)
{
    if (config->levelAugmentAdd == 0 && config->levelVariationPct == 0 &&
        config->minLevel == 0 && config->maxLevel == 0 &&
        config->manageEvolutions == FALSE && config->excludeFainted == FALSE &&
        config->scaleEVs == FALSE && config->scaleMoves == FALSE &&
        config->scaleItems == FALSE &&
        config->partySizeMode == PARTY_SIZE_SCALING_INHERIT &&
        config->partySizeSort == PARTY_SIZE_SORT_INHERIT)
        return &sDefaultConfig;   // undefined entry
    // else: explicit NONE, return it
}
```

### Evolution Management

**Algorithm:**

1. Check evolution overrides first (trade/stone/friendship species)
2. Otherwise find the level required to evolve INTO the current species
3. If the level is too low, devolve one stage
4. Recurse/repeat until a legal species is found (capped at 10 iterations)

**Example:** Skeledirge at level 15
- Skeledirge requires level 36 (Crocalor → Skeledirge)
- Level 15 < 36 → Illegal
- Check Crocalor at level 15; requires level 16 → Illegal
- Check Fuecoco at level 15; no pre-evolution → Legal
- **Result:** Use Fuecoco at level 15

**Code:**
```c
static bool8 IsSpeciesLegalAtLevel(u16 species, u8 level)
{
    #if B_SCALING_USE_OVERRIDES
    override = GetEvolutionOverride(species);
    if (override != NULL)
        return level >= override->minimumLevel;
    #endif

    u16 preEvo = GetSpeciesPreEvolution(species);
    if (preEvo == SPECIES_NONE)
        return TRUE;  // Base form, always legal

    requiredLevel = GetEvolutionLevelForSpecies(species);
    if (requiredLevel > 0 && level < requiredLevel)
        return FALSE;

    return IsSpeciesLegalAtLevel(preEvo, level);
}
```

Only `EVO_LEVEL` and `EVO_LEVEL_BATTLE_ONLY` are treated as level-based; everything else needs an entry in the overrides table to be gated at all.

### Ability Remapping

Devolution can strand a trainer's declared ability on a species that cannot have it — Gallade's Sharpness is not on Ralts — which trips the assert in `SetCorrectAbilityNum`. `GetScaledTrainerAbility` runs on the `TrainerMon` copy *before* generation:

1. If the ability is `ABILITY_NONE`, or the species wasn't devolved, return it unchanged.
2. If the devolved species already has that ability (common within a family), keep it.
3. Otherwise find which **slot** the ability occupied on the original species and return whatever sits in the same slot on the devolved species — a hidden ability stays hidden, a first ability stays first.
4. If that slot is empty, return `ABILITY_NONE` and let `GenerateMonFromTrainerMon` pick a legal ability itself.

### EV Scaling (opt-in)

When a trainer's config has `.scaleEVs = TRUE`, defined EVs are scaled proportionally to the scaled level using the EV-allocator algorithm:

```
budget = min(scaledLevel * 10, 510)
if (definedTotal <= budget):  pass through unchanged
else:                          scaled[i] = defined[i] * budget / definedTotal
```

This gives a level-1 mon 10 EVs to spend, a level-25 mon 250, and a level-51+ mon the full 510 — matching player progression. Truncation residual (a handful of EVs lost to integer division) is dropped.

`TryApplyScaledTrainerEVs` returns TRUE when scaling was applied; the caller in `battle_setup.c` then calls `CalculateMonStats` to rebuild stats. FALSE means the trainer didn't opt in and the vanilla EV path is used.

### Move Progression Tiers (opt-in)

Each move is classified into one of four tiers:

| Tier | Allowed at scaled level >= |
|---|---|
| `MOVE_TIER_DEFAULT` | always (no gate) |
| `MOVE_TIER_MID` | `B_SCALING_TIER_MID_MIN_LEVEL` (default 20) |
| `MOVE_TIER_LATE` | `B_SCALING_TIER_LATE_MIN_LEVEL` (default 40) |
| `MOVE_TIER_ENDGAME` | `B_SCALING_TIER_ENDGAME_MIN_LEVEL` (default 100) |

`src/data/move_progression_tiers.h` now covers every move in the game (934 entries), so the gate is fully data-driven rather than a partial curation. No move is currently tagged `ENDGAME`; the tier exists for hacks that want a post-league band.

**Predicate:** `IsMovePermittedAtLevel(move, level)` - TRUE if the tier threshold is met (or the move has no tier).

### Item Progression Tiers (opt-in)

Same four tiers and the same thresholds, applied to held items via `gItemProgressionTier[]`. When `.scaleItems = TRUE` and the scaled level is below the item's tier threshold, `MaybeStripTrainerItem` sets the held item to `ITEM_NONE`. Unlisted items are `ITEM_TIER_DEFAULT` and are never stripped.

### Moveset Filter (opt-in)

When `.scaleMoves = TRUE`, the moveset generated by `GenerateMonFromTrainerMon` is post-processed:

**Pass 1 — filter:** for each defined move, keep it if EITHER
1. it's in the *scaled* species' level-up learnset at level ≤ scaledLevel, OR
2. `IsMovePermittedAtLevel(move, scaledLevel)` returns TRUE.

Otherwise drop it.

**Pass 2 — topup:** for each empty slot remaining, pick the highest-level non-duplicate move from the scaled species' level-up learnset (≤ scaledLevel). Walking high → low ensures the strongest natural move available is chosen first. If the learnset runs out, the remaining slots stay empty.

**Example:** `Gyarados` defined with `Waterfall / Crunch / Earthquake / Dragon Dance`, scaled to level 12:
- Devolves to Magikarp (manageEvolutions).
- Magikarp's learnset at ≤12: `Splash / Tackle / Flail`. None of the four trainer moves are in it.
- Tier gate at L12: Earthquake (LATE), Dragon Dance (MID), Crunch (MID), Waterfall (MID) all blocked.
- All four dropped → topped up with `Flail / Tackle / Splash` from learnset.

Both `MON_DATA_MOVE*` and `MON_DATA_PP*` are written back for all four slots.

### Performance Optimization

**Party Level Caching:**

Party level calculations are cached per battle to avoid redundant loops. The cache is two-dimensional — the `excludeFainted` variants are stored separately because they disagree the moment a party member faints:

```c
#define PARTY_LEVEL_CACHE_SLOTS 3   // PARTY_AVG, PARTY_HIGHEST, PARTY_LOWEST

static struct {
    u8 level[2][PARTY_LEVEL_CACHE_SLOTS];
    bool8 cached[2][PARTY_LEVEL_CACHE_SLOTS];
} sPartyLevelCache = {0};
```

`LEVEL_SCALING_TO_LEVEL_CAP` is deliberately **not** cached — it's a cheap call and the cap can change between calls. `LEVEL_SCALING_NONE` returns 0 as the "don't scale" sentinel, which `CalculateScaledLevel` turns back into the trainer's authored level.

**Cache lifecycle:**
1. Invalidated at the top of `CreateNPCTrainerPartyFromTrainer`
2. Invalidated at the top of every `CreateWildMon`
3. First calculation per (mode, excludeFainted) pair stores its value
4. Subsequent calls in the same battle setup return the cached value

**Always enabled** — no config option needed (pure optimization, no gameplay impact)

> The earlier single-flag cache was a correctness bug, not just a slow path: one `cached` flag covered all modes, so the first mode computed in a battle would serve stale values to the others. Fixed alongside the test suite.

### Level Calculation Flow

**Trainer Pokémon:**
```
1. Pool draws the full intended team (DoTrainerPartyPool)
2. Invalidate the party level cache
3. For each drawn mon:
   a. Get trainer config (or global default)
   b. Calculate base level from mode
      - LEVEL_CAP → GetCurrentLevelCap()
      - PARTY_AVG / PARTY_HIGHEST / PARTY_LOWEST → cached party scan
   c. Apply augmentation: base + levelAugmentAdd (floored at 1)
   d. Apply % variation: reduce by random(0, base * levelVariationPct / 100)
      (floor of 1 when pct is non-zero)
   e. Clamp to min/max bounds
   f. Validate species for level (devolve if illegal)
4. SelectScaledTrainerParty: drop over-BST non-ace mons, then apply the
   party-size cap using the resolved sort mode (aces kept, moved to the front)
5. For each surviving mon:
   a. Remap ability onto the devolved species
   b. GenerateMonFromTrainerMon with the scaled level/species
   c. If .scaleItems: strip an over-tier held item
   d. If .scaleMoves: drop illegal moves, refill from learnset
   e. If .scaleEVs: rescale EVs to budget, then CalculateMonStats
6. On victory, prize money is read from the last generated mon's actual level
```

**Wild Pokémon:**
```
1. Use the wild config from level_scaling.h
2. Invalidate the party level cache
3. Calculate scaled level (same algorithm as trainer)
4. Validate species for level
5. CreateMonWithIVs with the scaled level & species
```

### Trainer Configuration Examples

**Example 1: Gym leader 2 levels above cap**
```c
[TRAINER_ROXANNE_1] = {
    .mode = LEVEL_SCALING_TO_LEVEL_CAP,
    .levelAugmentAdd = 2,
    .levelVariationPct = 0,
    .manageEvolutions = TRUE,
},
```

**Example 2: Random trainer with % variation**
```c
[TRAINER_YOUNGSTER_JOEY] = {
    .mode = LEVEL_SCALING_PARTY_AVG,
    .levelAugmentAdd = -5,        // 5 levels below player
    .levelVariationPct = 10,      // Random 0-10% reduction of base
    .manageEvolutions = TRUE,
},
// Result: If party avg = 30, Joey base = 25, variation up to 10% (~2-3 levels) → 22-25
```

**Example 3: Elite Four with clamps**
```c
[TRAINER_SIDNEY] = {
    .mode = LEVEL_SCALING_PARTY_AVG,
    .levelAugmentAdd = 5,
    .levelVariationPct = 5,
    .minLevel = 55,
    .maxLevel = 75,
    .manageEvolutions = TRUE,
},
```

**Example 4: Final-team trainer scaled down with full opt-in**
```c
[TRAINER_STEVEN] = {
    .mode = LEVEL_SCALING_PARTY_AVG,
    .levelAugmentAdd = 3,
    .manageEvolutions = TRUE,    // Devolve mons if scaledLevel too low
    .scaleEVs = TRUE,            // EV budget = min(scaledLevel * 10, 510)
    .scaleMoves = TRUE,          // Drop illegal moves, refill from learnset
    .scaleItems = TRUE,          // Strip Leftovers/Life Orb/etc. at low levels
},
// Define Steven's "final" team in trainers.party with fully-evolved mons and
// endgame movesets - at low scaled levels they'll devolve, drop unreachable
// moves and items, and use age-appropriate EV totals.
```

**Example 5: Early-game trainer with a trimmed team**
```c
[TRAINER_COOLTRAINER_WILTON_1] = {
    .mode = LEVEL_SCALING_PARTY_AVG,
    .manageEvolutions = TRUE,
    .partySizeMode = PARTY_SIZE_SCALING_BY_PLAYER_LEVEL,
    .partySizeSort = PARTY_SIZE_SORT_KEEP_HIGHEST_BST,
},
// At player avg level 15 the party-size table caps him to 3 mons, and the
// three strongest post-devolution mons are the ones kept.
```

**Example 6: Using preset macros**
```c
[TRAINER_RIVAL] = LEVEL_SCALING_CONFIG_PARTY_HIGHEST,
```

**Example 7: Explicit opt-out**
```c
[TRAINER_WALLY_VR_1] = LEVEL_SCALING_CONFIG_NONE,
```

### Wild Pokémon Example

**Scenario:** Trainers at party average, wild several levels lower with variation
```c
// config/level_scaling.h
B_TRAINER_SCALING_DEFAULT_MODE     = LEVEL_SCALING_PARTY_AVG
B_TRAINER_SCALING_LEVEL_AUGMENT    = 0

B_WILD_SCALING_DEFAULT_MODE        = LEVEL_SCALING_PARTY_AVG
B_WILD_SCALING_LEVEL_AUGMENT       = -5
B_WILD_SCALING_LEVEL_VARIATION_PCT = 10
```

**Result with party average = 35:**
- Trainers: Level 35
- Wild Pokémon: Level 27-30 (35 — 5 = 30, minus a random 0-10% of 30)

---

## Testing

### Automated tests

`test/level_scaling.c` holds 38 tests that exercise the system directly, without needing a battle:

```bash
make check TESTS="level_scaling"                # substring match
make check TESTS="test/level_scaling.c"         # exact file
```

Coverage by group:

| Group | What it asserts |
|---|---|
| Party base level | PARTY_AVG/HIGHEST/LOWEST derivation, average truncates rather than rounds, empty party falls back to 1, `LEVEL_SCALING_NONE` returns the 0 sentinel |
| excludeFainted | Fainted mons omitted when set, counted when not, both variants read correctly from a warm cache |
| Cache | `InvalidatePartyLevelCache` refreshes, every mode reads correctly from a warm cache |
| Augment / variation / clamp | Augment shifts the base, a negative augment can't push below 1, variation only ever *reduces*, never exceeds the configured %, a pct of 0 gives no spread, a non-zero pct always gives ≥1 level of spread, min/max clamps hold |
| Evolution management | Devolves an illegal species, leaves a legal one, respects `manageEvolutions = FALSE`, overrides gate non-level evolutions, species without an override aren't gated |
| Tier gates | `IsMovePermittedAtLevel` / `IsItemPermittedAtLevel` gate by tier; untiered moves and items always pass |
| EV scaling | Budget of 10/level, totals already within budget untouched, budget caps at 510, skipped for trainers that haven't opted in |
| Party selection | `SelectScaledTrainerParty` drops non-ace mons over the BST ceiling, keeps those within it, always fields at least one mon |
| Wild | Wild variation only reduces; wild species devolve to match the scaled level |
| Ability remap | Devolved species keeps the trainer's ability slot; an ability the devolved species still has is left alone; an unscaled species is untouched |

Two details worth knowing when writing new tests:

- Random variation is asserted over `VARIATION_SAMPLES` (100) draws rather than a single value, so the tests check the observed *range*.
- TEST builds replace `gTrainers` with the small table generated from `test/battle/trainer_control.party`, so real trainer ids have a NULL party there. `TRAINER_WITH_TEST_PARTY` (id 1) is defined in that table and absent from `gTrainerLevelScalingRules`, so it resolves to the global default config. `gTrainerLevelScalingRules` itself is real in both builds, so a test that only needs a *config* can still name a real trainer.

### Test-build configuration

`include/config/test.h` forces the default trainer mode off:

```c
#undef  B_TRAINER_SCALING_DEFAULT_MODE
#define B_TRAINER_SCALING_DEFAULT_MODE      LEVEL_SCALING_NONE
```

This is required, not cosmetic. With scaling on by default, every upstream trainer-generation test sees a party whose levels, slots, items, moves and EVs have been rewritten, and `CalculateScaledLevel` additionally consumes RNG, desyncing anything downstream that depends on the RNG stream. Setting the default to `NONE` makes every trainer *without an explicit rule* behave exactly as upstream; scaling itself is still tested by naming a trainer that has a rule.

`include/constants/global.h` includes `config/level_scaling.h` so that this `#undef` sees the original definition.

### Manual test (in-game)

1. Debug Menu → Scripts → **Script 1** to set up the test party
	- **Dragonite** Level 10 (lowest)
	- **Metagross** Level 20
	- **Garchomp** Level 30
	- **Salamence** Level 40
	- **Tyranitar** Level 50
	- **Lucario** Level 60 (highest)
	- Sets all 8 badges (level cap = 70)
	- **Party Average = 35**
2. Run **Scripts 2-7** to test each mode:
   - **Script 2 (Roxanne):** all enemies at the level cap (70). Try with fewer badges.
   - **Script 3 (Brawly):** all enemies at 38 (party avg 35 + 3). Faint some mons before the battle and watch the average recalculate.
   - **Script 4 (Wattson):** enemies at 54-60 (party highest 60, up to 10% reduction).
   - **Script 5 (Flannery):** enemies at 15 (party lowest 10 + 5) — also the EV + moveset test. Check the summary screen for devolved species, dropped TM moves (no Earthquake/Stone Edge), and EV totals ≤ ~150.
   - **Script 6 (Norman):** party highest + 2 with 10% variation, clamped to 25-50. Use a low-level party to see the min clamp bite.
   - **Script 7 (Winona):** level cap − 20 (50), devolved species. Look for pre-evolutions — Dragonair instead of Dragonite — while trade evolutions (Alakazam, Gengar) stay evolved thanks to the overrides.
3. **Walk in grass/surf:** wild levels scale off the party average with the wild config's augment and variation applied.

### Known gaps

- BST-based party filtering has had limited stress testing in real play; the automated tests cover the selection logic but not the full range of pool configurations.
- `B_SCALING_DEBUG_PRINT` is a placeholder with no output attached.
- The wild-encounter path has no per-area or per-species override — all wild mons share one config.

---

## Credits

**Design & Implementation:** fisham33

**Inspiration:**
- ravepossum's trainer_level_scaling branch