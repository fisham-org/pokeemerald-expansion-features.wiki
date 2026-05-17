# Intelligent Level Scaling System
This guide documents the complete intelligent level scaling system for pokeemerald-expansion, enabling dynamic trainer and wild Pokémon level adjustment for non-linear gameplay.

**Credits:** fisham33

**Note:** on May 17 I committed a couple major enhancement made to this branch & while I've tested it quite a lot, there are a lot of edge cases that in theory should work, but I have not had the time to stress test (specifically re. BST-based filtering).

The initial version of this branch had minimal AI use, but for the version pushed on May 17, I used Claude to solve some of the trickier sorting/filtering logic I was struggling with.

---

## Overview

A flexible, opt-out level scaling system that automatically adjusts trainer and wild Pokémon levels, held items, moves, and party sizes, based on player progression while managing evolution stages to prevent illegal Pokémon appearances.

---

### Features
- **6 scaling modes**: None, Level Cap, Party Average, Party Highest/Lowest, Party+PC Highest
- **Trainer opt-out system**: All trainers scaled by default, override specific trainers
- **Wild Pokémon scaling**: Independent configuration with same flexibility as trainers
- **Level augmentation**: Add/subtract levels from calculated base (±127 range)
- **% level variation**: Randomize levels within a configured percentage (auto-scales with level)
- **Min/Max clamping**: Enforce level boundaries per trainer or globally
- **Evolution management**: Auto-devolve Pokémon when level too low for evolution
- **Evolution overrides**: 70+ manual overrides for trade/stone/special evolutions
- **EV scaling (opt-in)**: Scale defined EVs proportionally to scaled level (10/level, cap 510)
- **Moveset filter (opt-in)**: Drop trainer moves that aren't legal for the scaled species/level; refill from learnset
- **Move progression tiers**: Tier-bucket gate (Default / Mid / Late / Endgame) for non-natural moves
- **Item progression tiers**: Tier-bucket gate (Default / Mid / Late / Endgame) strips over-tier held items at low scaled levels (opt-in `.scaleItems`)
- **Party-size scaling**: Caps how many mons a trainer fields based on player party size or a player avg-level threshold table (per-trainer `.partySizeMode`, global `B_TRAINER_PARTY_SIZE_MODE`)
- **Party-size drop order**: When the cap reduces a team, choose which mons are dropped — keep highest/lowest BST (evaluated on the *final* post-devolution species), random, or declaration order (per-trainer `.partySizeSort`, global `B_TRAINER_PARTY_SIZE_SORT`)
- **Performance optimized**: Party level calculations cached per battle
- **Exclude fainted**: Option to exclude fainted Pokémon from party calculations
- **Zero save data**: No save block modifications required

---

## What Changed and Why

### Constants & Configuration

**New Config File:** `include/config/level_scaling.h`

Master toggles:
```c
#define B_LEVEL_SCALING_ENABLED         TRUE  // Enable entire system
```

Trainer defaults (apply to all trainers unless overridden):
```c
#define B_TRAINER_SCALING_ENABLED             TRUE
#define B_TRAINER_SCALING_DEFAULT_MODE        LEVEL_SCALING_TO_LEVEL_CAP
#define B_TRAINER_SCALING_LEVEL_AUGMENT       1     // ±127 levels
#define B_TRAINER_SCALING_LEVEL_VARIATION_PCT 10    // Random reduction as % of base level (0–100)
#define B_TRAINER_SCALING_MIN_LEVEL           0     // 0 = no minimum
#define B_TRAINER_SCALING_MAX_LEVEL           0     // 0 = no maximum
#define B_TRAINER_SCALING_MANAGE_EVOLUTIONS   TRUE
#define B_TRAINER_SCALING_EXCLUDE_FAINTED     FALSE
#define B_TRAINER_SCALING_SCALE_EVS           FALSE // Opt-in: scale defined EVs to scaled level
#define B_TRAINER_SCALING_SCALE_MOVES         FALSE // Opt-in: filter trainer moves by legality at scaled level
#define B_TRAINER_SCALING_SCALE_ITEMS         FALSE // Opt-in: strip held items above allowed tier at scaled level
```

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
Per-trainer override: set `.partySizeMode` in `level_scaling_rules.h`
(0 / `PARTY_SIZE_SCALING_INHERIT` falls back to the global default). The
avg-level table lives in `src/data/level_scaling_party_size_tiers.h`:
```c
const struct PartySizeTier gPartySizeScalingTiers[] = {
    { .maxAvgLevel = 15,  .maxPartySize = 3 },
    { .maxAvgLevel = 25,  .maxPartySize = 4 },
    { .maxAvgLevel = 40,  .maxPartySize = 5 },
    { .maxAvgLevel = 50,  .maxPartySize = 6 },
};
```
When the cap reduces a team, `B_TRAINER_PARTY_SIZE_SORT` (per-trainer
`.partySizeSort`, 0 = inherit) decides which mons are dropped:
`PARTY_SIZE_SORT_NONE` (drop the tail / pool order),
`PARTY_SIZE_SORT_KEEP_HIGHEST_BST` (drop lowest BST),
`PARTY_SIZE_SORT_KEEP_LOWEST_BST` (drop highest BST), or
`PARTY_SIZE_SORT_RANDOM`. BST is computed *after* level scaling and
devolution, so e.g. a Heracross devolved to a low-level form is ranked on the
devolved form's stats, not Heracross's.

Pool interaction is hybrid: with `PARTY_SIZE_SORT_NONE` the reduced count is
requested from the pool directly (pool stays authoritative, just fewer mons).
With a BST/RANDOM sort the full intended team is drawn from the pool and then
trimmed — a deliberate override of pool selection.

BST ceilings per tier filter mons *before* the sort-based trim — any mon whose
post-scale BST exceeds the ceiling is dropped regardless of sort mode:
```c
#define B_SCALING_BST_BELOW_MID         400   // level < MID threshold
#define B_SCALING_BST_MID               540   // level MID–LATE
#define B_SCALING_BST_LATE              999   // level LATE–ENDGAME (no limit)
#define B_SCALING_BST_ABOVE_ENDGAME     999   // level ENDGAME+ (no limit)
```

Ace mon exemption: mons tagged `MON_POOL_TAG_ACE` bypass both the BST ceiling
filter and the party-size trim when this is TRUE:
```c
#define B_TRAINER_PARTY_ACE_EXEMPT      TRUE
```

Held-item tiers are curated in `src/data/item_progression_tiers.h` (sparse
`gItemProgressionTier[ITEMS_COUNT]`; unlisted items default to
`ITEM_TIER_DEFAULT` and are never stripped). When a held item's tier exceeds
the scaled level's allowance, the item is set to `ITEM_NONE`. A trainer is
never given *more* mons than its defined party — the cap only reduces.

Wild Pokémon defaults:
```c
#define B_WILD_SCALING_ENABLED              TRUE
#define B_WILD_SCALING_DEFAULT_MODE         LEVEL_SCALING_PARTY_AVG
#define B_WILD_SCALING_LEVEL_AUGMENT        -3
#define B_WILD_SCALING_LEVEL_VARIATION_PCT  15      // Random reduction as % of base level
#define B_WILD_SCALING_MIN_LEVEL            0
#define B_WILD_SCALING_MAX_LEVEL            0
#define B_WILD_SCALING_MANAGE_EVOLUTIONS    TRUE
#define B_WILD_SCALING_EXCLUDE_FAINTED      FALSE
```

Evolution system:
```c
#define B_SCALING_USE_OVERRIDES         TRUE  // Enable evolution overrides
#define B_SCALING_DEBUG_PRINT           FALSE // Debug console output
```

**New Header:** `include/level_scaling.h`

Scaling modes enum:
```c
enum LevelScalingMode {
    LEVEL_SCALING_NONE,                    // Vanilla behavior
    LEVEL_SCALING_TO_LEVEL_CAP,            // Scale to current level cap
    LEVEL_SCALING_PARTY_AVG,               // Player's average party level
    LEVEL_SCALING_PARTY_HIGHEST,           // Player's highest level
    LEVEL_SCALING_PARTY_LOWEST,            // Player's lowest level
    LEVEL_SCALING_PARTY_OR_PC_HIGHEST,     // Highest in party or PC
};
```

Configuration structure:
```c
struct LevelScalingConfig {
    u8 mode;                    // enum LevelScalingMode
    s8 levelAugmentAdd;         // Add/subtract from base (-127 to +127)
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

Item progression tier (gates held items on a scaled-down mon):
```c
enum ItemProgressionTier {
    ITEM_TIER_DEFAULT = 0,  // Always allowed (no gate)
    ITEM_TIER_MID,          // >= B_SCALING_TIER_MID_MIN_LEVEL
    ITEM_TIER_LATE,         // >= B_SCALING_TIER_LATE_MIN_LEVEL
    ITEM_TIER_ENDGAME,      // >= B_SCALING_TIER_ENDGAME_MIN_LEVEL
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

**New:** `src/level_scaling.c` (520 lines)

Key functions:
- `CalculatePlayerPartyBaseLevel()` - Calculates base level from player's party (cached)
- `CalculateScaledLevel()` - Applies augmentation, % variation, and clamping to base level
- `GetTrainerLevelScalingConfig()` - Returns config for trainer, defaults to global config
- `ValidateSpeciesForLevel()` - Devolves species if level too low for evolution
- `GetEvolutionLevelForSpecies()` - Finds level required to evolve into species
- `IsSpeciesLegalAtLevel()` - Checks if species can exist at level
- `GetPreEvolution()` - Finds what evolves into given species
- `GetEvolutionOverride()` - Retrieves manual override for trade/stone evolutions
- `InvalidatePartyLevelCache()` - Clears cached party levels for new battle
- `CalculateWildScaledLevel()` - Calculates wild Pokémon level from config
- `CalculateWildScaledSpecies()` - Devolves wild Pokémon if needed
- `TryApplyScaledTrainerEVs()` - When `.scaleEVs`, scales EVs to `min(level*10, 510)` budget
- `IsMovePermittedAtLevel()` - Tier-gate predicate for trainer-defined moves
- `MaybeFilterTrainerMoves()` - When `.scaleMoves`, filters illegal moves and tops up from learnset

**New:** `include/level_scaling.h` (120 lines)
- Public API declarations for all scaling functions
- Configuration structure definitions
- Helper macro definitions

**New:** `src/data/level_scaling_rules.h` (150 lines)
- Per-trainer configuration overrides using designated initializers
- Sparse array indexed by TRAINER_ID
- Well-documented examples for common scenarios

**New:** `src/data/level_scaling_evolution_overrides.h` (90 lines)
- 70+ evolution overrides for non-level-based evolutions
- Trade evolutions (Gengar, Alakazam, Machamp, etc.)
- Stone evolutions (Ninetales, Arcanine, Clefable, etc.)
- Friendship evolutions (Crobat, Blissey, etc.)
- Special evolutions (Milotic, Sylveon, etc.)

**New:** `src/data/move_progression_tiers.h`
- Sparse `gMoveProgressionTier[MOVES_COUNT]` array indexed by move ID
- Anything not listed defaults to `MOVE_TIER_DEFAULT` (no gate)
- Used by `IsMovePermittedAtLevel` and the moveset filter
- For wide curation, `tools/dump_move_tiers.py` generates a power-heuristic
  stub of every move (≥120 → ENDGAME, ≥90 → LATE, ≥70 → MID, else DEFAULT)
  with `// power=X cat=Y` comments per line for hand-editing.

---

### Battle System

**Modified:** `src/battle_main.c` (+30 lines)

Integration point in `CreateNPCTrainerPartyFromTrainer()`:
- Added cache invalidation at battle start (line ~1892)
- Added scaling logic before `CreateMon()` call (line ~1960-1975)
- Calculates scaled level and species BEFORE Pokémon creation
- Passes scaled values to CreateMon instead of modifying after

Key changes:
```c
// Before CreateMon, calculate scaled level and species
#if B_LEVEL_SCALING_ENABLED
u8 scaledLevel = partyData[monIndex].lvl;
u16 scaledSpecies = partyData[monIndex].species;
const struct LevelScalingConfig *config = GetTrainerLevelScalingConfig(trainerId);
if (config->mode != LEVEL_SCALING_NONE)
{
    scaledLevel = CalculateScaledLevel(config, partyData[monIndex].lvl);
    scaledSpecies = ValidateSpeciesForLevel(partyData[monIndex].species,
                                             scaledLevel,
                                             config->manageEvolutions);
}
CreateMon(&party[i], scaledSpecies, scaledLevel, ...);
#endif
```

**Modified:** `include/battle_main.h` (+1 line)
- Updated `CreateNPCTrainerPartyFromTrainer()` signature to include `u16 trainerId` parameter

**Modified:** `src/debug.c` (+2 lines)
- Updated debug battle calls to pass `TRAINER_NONE` as trainerId

**Modified:** `test/battle/trainer_control.c` (+13 lines)
- Updated all test calls to include trainerId parameter

---

### Wild Encounters

**Modified:** `src/wild_encounter.c` (+5 lines)

Integration in `CreateWildMon()`:
```c
// Apply level scaling for wild encounters
#if B_LEVEL_SCALING_ENABLED && B_WILD_SCALING_ENABLED
level = CalculateWildScaledLevel(species, level);
// Apply species scaling (evolution management)
species = CalculateWildScaledSpecies(species, level);
#endif
```

Changes:
- Added `#include "level_scaling.h"`
- Level scaling applied before ZeroEnemyPartyMons()
- Species validation happens after level calculation
- Works for all encounter types (grass, fishing, surfing, rock smash, etc.)

---

### Debug & Testing

**New:** `data/scripts/debug.inc` (+180 lines)

Test scripts accessible via Debug Menu → Scripts:

**Script 1:** Quick Party Setup
- Creates test party with levels 10, 20, 30, 40, 50, 60
- Strong Pokémon (Dragonite, Metagross, Garchomp, Salamence, Tyranitar, Lucario)
- Perfect IVs, competitive EVs, competitive movesets
- Sets all 8 badges (level cap = 70)
- Party average = 35

**Scripts 3-8:** Scaling Tests
- Script 3 (Roxanne): Scale to level cap
- Script 4 (Brawly): Party average + 3
- Script 5 (Wattson): Party highest ± 2 variation
- Script 6 (Flannery): Party lowest + 5
- Script 7 (Norman): Party/PC highest with min/max clamps
- Script 8 (Winona): Evolution management test (level cap - 20)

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

```c
const struct LevelScalingConfig *GetTrainerLevelScalingConfig(u16 trainerId)
{
    static const struct LevelScalingConfig sDefaultConfig = {
        .mode = B_TRAINER_SCALING_DEFAULT_MODE,
        .levelAugmentAdd = B_TRAINER_SCALING_LEVEL_AUGMENT,
        // ... other defaults from config
    };

    if (trainerId >= ARRAY_COUNT(gTrainerLevelScalingRules))
        return &sDefaultConfig;

    const struct LevelScalingConfig *config = &gTrainerLevelScalingRules[trainerId];

    // Check if undefined (all zeros) vs explicit opt-out
    if (config->mode == LEVEL_SCALING_NONE) {
        if (all_fields_zero) // Undefined
            return &sDefaultConfig;
        // else: Explicit NONE, return it
    }

    return config;
}
```

### Evolution Management

**Algorithm:**

1. Get pre-evolution chain recursively
2. Check level required to evolve INTO current species
3. If level too low, devolve to previous stage
4. Repeat until finding legal species for level

**Example:** Skeledirge at level 15
- Skeledirge requires level 36 (Crocalor → Skeledirge)
- Level 15 < 36 → Illegal
- Check Crocalor at level 15
- Crocalor requires level 16 (Fuecoco → Crocalor)
- Level 15 < 16 → Illegal
- Check Fuecoco at level 15
- Fuecoco has no pre-evolution → Legal
- **Result:** Use Fuecoco at level 15

**Code:**
```c
static bool8 IsSpeciesLegalAtLevel(u16 species, u8 level)
{
    // Check evolution overrides first (for trade/stone evolutions)
    #if B_SCALING_USE_OVERRIDES
    override = GetEvolutionOverride(species);
    if (override != NULL)
        return level >= override->minimumLevel;
    #endif

    // Check if this is a base form
    u16 preEvo = GetPreEvolution(species);
    if (preEvo == SPECIES_NONE)
        return TRUE;  // Base form, always legal

    // Get level required to evolve into this species
    requiredLevel = GetEvolutionLevelForSpecies(species);
    if (requiredLevel > 0 && level < requiredLevel)
        return FALSE;  // Level too low

    // Recursively check pre-evolution
    return IsSpeciesLegalAtLevel(preEvo, level);
}
```

### EV Scaling (opt-in)

When a trainer's config has `.scaleEVs = TRUE`, defined EVs are scaled
proportionally to the scaled level using the EV-allocator algorithm:

```
budget = min(scaledLevel * 10, 510)
if (definedTotal <= budget):  pass through unchanged
else:                          scaled[i] = defined[i] * budget / definedTotal
```

This gives a level-1 mon 10 EVs to spend, a level-25 mon 250, and a level-51+
mon the full 510 - matching player progression. Truncation residual (a handful
of EVs lost to integer division) is dropped.

Implementation: `TryApplyScaledTrainerEVs` returns TRUE when scaling is
applied; the caller (`battle_main.c`) skips the vanilla SetMonData EV path in
that case.

### Move Progression Tiers (opt-in)

Each move can be classified into one of four tiers:

| Tier | Allowed at scaled level >= |
|---|---|
| `MOVE_TIER_DEFAULT` | always (no gate) |
| `MOVE_TIER_MID` | `B_SCALING_TIER_MID_MIN_LEVEL` (default 20) |
| `MOVE_TIER_LATE` | `B_SCALING_TIER_LATE_MIN_LEVEL` (default 40) |
| `MOVE_TIER_ENDGAME` | `B_SCALING_TIER_ENDGAME_MIN_LEVEL` (default 100) |

Per-move classifications live in `src/data/move_progression_tiers.h` (sparse
array, anything unlisted defaults to `MOVE_TIER_DEFAULT`). The starter set
covers ~80 high-impact moves; for wider curation, run
`tools/dump_move_tiers.py` which auto-suggests tiers from base power.

**Predicate:** `IsMovePermittedAtLevel(move, level)` - TRUE if the tier
threshold is met (or the move has no tier).

### Moveset Filter (opt-in)

When `.scaleMoves = TRUE`, after `CustomTrainerPartyAssignMoves` runs we
post-process the assigned moveset:

**Pass 1 - filter:** for each defined move, keep it if EITHER
1. it's in the *scaled* species' level-up learnset at level ≤ scaledLevel, OR
2. `IsMovePermittedAtLevel(move, scaledLevel)` returns TRUE.

Otherwise drop it.

**Pass 2 - topup:** for each empty slot remaining, pick the highest-level
non-duplicate move from the scaled species' level-up learnset (≤ scaledLevel).
Walking high → low ensures the strongest natural move available is chosen
first.

**Example:** `Gyarados` defined with `Waterfall / Crunch / Earthquake / Dragon
Dance`, scaled to level 12:
- Devolves to Magikarp (manageEvolutions).
- Magikarp's learnset at ≤12: `Splash / Tackle / Flail`. None of the four
  trainer moves are in it.
- Tier gate at L12: Earthquake (LATE), Dragon Dance (MID), Crunch (MID),
  Waterfall (MID) all blocked.
- All four dropped → topped up with `Flail / Tackle / Splash` from learnset.

Both `MON_DATA_MOVE*` and `MON_DATA_PP*` are written back.

### Performance Optimization

**Party Level Caching:**

Party level calculations are cached per battle to avoid redundant loops:

```c
static struct {
    u8 partyAverage;
    u8 partyHighest;
    u8 partyLowest;
    u8 partyOrPCHighest;
    bool8 cached;
} sPartyLevelCache;
```

**Cache lifecycle:**
1. Invalidated at battle start (`firstTrainer == TRUE`)
2. First calculation stores all 4 values
3. Subsequent calls return cached values
4. Massive performance gain for `PARTY_OR_PC_HIGHEST` (scans all 420 PC slots)

**Always enabled** - no config option needed (pure optimization, no gameplay impact)

### Level Calculation Flow

**Trainer Pokémon:**
```
1. Get trainer config (or default)
2. Calculate base level from mode
   - LEVEL_CAP → GetCurrentLevelCap()
   - PARTY_AVG → GetPlayerPartyAverageLevel()
   - PARTY_HIGHEST → GetPlayerPartyHighestLevel()
   - etc.
3. Apply augmentation: base + levelAugmentAdd
4. Apply % variation: reduce by random(0, base * levelVariationPct / 100)
   (floor of 1 when pct is non-zero)
5. Clamp to min/max bounds
6. Validate species for level (devolve if illegal)
7. Pass scaled level & species to CreateMon()
8. CustomTrainerPartyAssignMoves writes trainer-defined moves
9. If .scaleMoves: MaybeFilterTrainerMoves drops illegal moves, refills from learnset
10. If .scaleEVs: TryApplyScaledTrainerEVs scales EVs proportionally; else vanilla EV set
```

**Wild Pokémon:**
```
1. Use wild config from level_scaling.h
2. Calculate scaled level (same as trainer)
3. Validate species for level
4. Pass scaled level & species to CreateWildMon()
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
},
// Define Steven's "final" team in trainers.party with fully-evolved mons and
// endgame movesets - at low scaled levels they'll devolve, drop unreachable
// moves, and use age-appropriate EV totals.
```

**Example 5: Using preset macros**
```c
[TRAINER_RIVAL] = LEVEL_SCALING_CONFIG_PARTY_HIGHEST,
```

**Example 6: Explicit opt-out**
```c
[TRAINER_WALLY_VR_1] = LEVEL_SCALING_CONFIG_NONE,
```

### Wild Pokémon Example

**Scenario:** Trainers at party average, wild 5 levels lower with variation
```c
// config/level_scaling.h
B_TRAINER_SCALING_DEFAULT_MODE = LEVEL_SCALING_PARTY_AVG
B_TRAINER_SCALING_LEVEL_AUGMENT = 0

B_WILD_SCALING_DEFAULT_MODE = LEVEL_SCALING_PARTY_AVG
B_WILD_SCALING_LEVEL_AUGMENT = -5
B_WILD_SCALING_LEVEL_VARIATION = 3
```

**Result with party average = 35:**
- Trainers: Level 35
- Wild Pokémon: Level 27-30 (35 - 5 - random(0-3))

---

## Testing

### Quick Test (Recommended)

1. Start new game, use Debug Menu → Scripts → Script 1 to setup test party
	- **Dragonite** Level 10 (lowest)
	- **Metagross** Level 20
	- **Garchomp** Level 30
	- **Salamence** Level 40
	- **Tyranitar** Level 50
	- **Lucario** Level 60 (highest)
	- Sets all 8 badges (level cap = 70)
	- **Party Average = 35**
2. Run Scripts 3-8 to test each scaling mode:
   - **Script 3:**
	   - All enemies level 70 (level cap)
	   - Try with different badge counts
   - **Script 4:**
	   - All enemies level 38 (party avg 35 + 3)
	   - Faint some mons before battle, see average recalculate
   - **Script 5:**
	   - Enemies level 58-60 (party high 60 ± 2)
   - **Script 6:**
	   - All enemies level 15, devolved species (party low 10 + 5)
   - **Script 7:**
	   - All enemies level 50 (clamped to max)
	   - Store level 100 in PC, still **50**
	   - Use low level party, enemies at **25** (min clamp)
- **Script 8:**
	- All enemies level 50, devolved species (cap 70 - 20)
	* ***Look for pre-evolutions!**
		- Dragonair instead of Dragonite
		- Trade evolutions stay (Alakazam, Gengar) due to overrides
- **Walk in grass/surf:**
	- Wild levels = **35** (party average)

### Comprehensive Testing

**Trainer Scaling:**
- ✅ Regular trainers scale to default mode
- ✅ Dungeon trainers scale automatically
- ✅ Gym leaders use custom configs from rules file
- ✅ Opt-out trainers keep original levels
- ✅ Level augmentation adds/subtracts correctly
- ✅ Level variation creates random spread
- ✅ Min/max clamping enforces boundaries
- ✅ excludeFainted affects party calculations

**Wild Pokémon:**
- ✅ Wild encounters scale to configured mode
- ✅ Wild augmentation/variation works independently
- ✅ Wild min/max clamping works
- ✅ All encounter types scale (grass, fishing, surfing, etc.)

**Evolution Management:**
- ✅ Pokémon devolve when level too low
- ✅ Multi-stage evolutions handled correctly (Fuecoco → Crocalor → Skeledirge)
- ✅ Trade evolutions use overrides (Gengar, Alakazam stay evolved at low levels)
- ✅ Stone evolutions use overrides (Ninetales, Arcanine at configured minimums)
- ✅ Base forms always legal

**EV Scaling (`.scaleEVs`):**
- ✅ Defined EVs ≤ budget pass through unchanged
- ✅ Defined EVs > budget scale proportionally to `min(level*10, 510)`
- ✅ Per-stat ratios preserved
- ✅ Falls back to vanilla SetMonData EV path when not opted in

**Moveset Filter (`.scaleMoves`):**
- ✅ Moves in scaled species' learnset at ≤ scaledLevel always kept
- ✅ Moves passing tier gate kept even if not in learnset
- ✅ Moves failing both tests are dropped
- ✅ Empty slots topped up from learnset, highest-level first, no duplicates
- ✅ PP recalculated for all final slots

**Edge Cases:**
- ✅ Empty party defaults to level 1
- ✅ All fainted party with excludeFainted=TRUE defaults to level 1
- ✅ PC scanning works for PARTY_OR_PC_HIGHEST mode
- ✅ Cache invalidation works between battles
- ✅ Double battles create scaled parties correctly

---

## Credits

**Design & Implementation:** fisham33

**Inspiration:** 
- ravepossum's trainer_level_scaling branch (identified correct integration point)

**Testing:** fisham33