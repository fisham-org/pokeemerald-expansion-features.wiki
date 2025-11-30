# Intelligent Level Scaling System
This guide documents the complete intelligent level scaling system for pokeemerald-expansion, enabling dynamic trainer and wild Pokémon level adjustment for non-linear gameplay.

Credits: [fisham33](https://github.com/fisham33)

---
## Installation
Either pull this branch directly:
```
  git pull https://github.com/fisham-org/pokeemerald-expansion-features.git refs/heads/feature/level-scaling
```

Or add this repo as a remote, pull the branch, then (optionally) delete the remote:
```
  git remote add fisham-org https://github.com/fisham-org/pokeemerald-expansion-features
  git pull fisham-org feature/level-scaling
```

---

## Overview

A flexible, opt-out level scaling system that automatically adjusts trainer and wild Pokémon levels based on player progression while managing evolution stages to prevent illegal Pokémon appearances.

**Note: when scaled down, evolved Pokemon are de-evolved (e.g. level 10 Charizard is scaled to Charmander). By design, this doesn't work in reverse (e.g. a level 50 Charmander isn't evolved to Charizard). It's best to design trainers with their fully-evolved team in mind and let the system de-evolve them as required.**

### Examples:

https://github.com/user-attachments/assets/83a1ce27-80e8-4b45-a86f-a5e4fe88081f

Test case: Trainer's team scales to the current level cap (in this case, 8 badges/level 100)

https://github.com/user-attachments/assets/6167944e-8509-4189-b1f2-4c8dba4e46d6

Test case: Trainer's team scales to the average level Pokemon in the player's party excluding fainted pokemon, +3 (in this case, the average level of the player's party is 35, +3 = 38)

https://github.com/user-attachments/assets/7bfe868e-c9d8-47b2-ad54-b1c82dfca03b

Test case: Trainer's team scales to the highest level Pokemon in the player's party, then reduced by a random number between 0-2 (in this case, scale to 60, then randomly subtract 0, 1, or 2 levels = 58 to 60)

https://github.com/user-attachments/assets/88e11b8a-1c40-4c11-a973-80786c36ec42

Test case: Trainer's team scales to the lowest level Pokemon in the player's party, +5 (in this case, level 10 + 5 = 15)

https://github.com/user-attachments/assets/1c076838-08cd-4ace-9c16-3f2a430e39e8

Test case: Default Victory Road encounters/trainers with low level team - Lairon de-evolved to Aron; Cooltrainer Albert sends out Magnemite instead of Magneton.

https://github.com/user-attachments/assets/44f0ad44-19b6-4558-a716-29826319af30

Test case: Default Victory Road encounters/trainers with high level team (level 100 Bulbasaur) - high level Golbat; Cooltrainer Albert with level 100 team.

---

### Features
- **5 scaling modes**: None, Level Cap, Party Average, Party Highest/Lowest
- **Trainer opt-out system**: All trainers scaled by default, override specific trainers
- **Wild Pokémon scaling**: Independent configuration with same flexibility as trainers
- **Level augmentation**: Add/subtract levels from calculated base (±127 range)
- **Random variation**: Randomize levels within range for encounter variety
- **Min/Max clamping**: Enforce level boundaries per trainer or globally
- **Evolution management**: Auto-devolve Pokémon when level too low for evolution
- **Evolution overrides**: 70+ manual overrides for trade/stone/special evolutions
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
#define B_TRAINER_SCALING_DEFAULT_MODE      LEVEL_SCALING_TO_LEVEL_CAP
#define B_TRAINER_SCALING_LEVEL_AUGMENT     0    // ±127 levels
#define B_TRAINER_SCALING_LEVEL_VARIATION   0    // Random 0-255 reduction
#define B_TRAINER_SCALING_MIN_LEVEL         0    // 0 = no minimum
#define B_TRAINER_SCALING_MAX_LEVEL         0    // 0 = no maximum
#define B_TRAINER_SCALING_MANAGE_EVOLUTIONS TRUE
#define B_TRAINER_SCALING_EXCLUDE_FAINTED   FALSE
```

Wild Pokémon defaults:
```c
#define B_WILD_SCALING_ENABLED              TRUE
#define B_WILD_SCALING_DEFAULT_MODE         LEVEL_SCALING_TO_LEVEL_CAP
#define B_WILD_SCALING_LEVEL_AUGMENT        0
#define B_WILD_SCALING_LEVEL_VARIATION      0
#define B_WILD_SCALING_MIN_LEVEL            0
#define B_WILD_SCALING_MAX_LEVEL            0
#define B_WILD_SCALING_MANAGE_EVOLUTIONS    TRUE
#define B_WILD_SCALING_EXCLUDE_FAINTED      TRUE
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
};
```

Configuration structure:
```c
struct LevelScalingConfig {
    u8 mode;                    // enum LevelScalingMode
    s8 levelAugmentAdd;         // Add/subtract from base (-127 to +127)
    u8 levelVariation;          // Random reduction (0-255)
    u8 minLevel;                // Minimum level (0 = no minimum)
    u8 maxLevel;                // Maximum level (0 = no maximum)
    bool8 manageEvolutions;     // Auto-devolve if needed
    bool8 excludeFainted;       // Exclude fainted from party calcs
    u8 reserved[1];             // Future expansion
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
- `CalculateScaledLevel()` - Applies augmentation, variation, and clamping to base level
- `GetTrainerLevelScalingConfig()` - Returns config for trainer, defaults to global config
- `ValidateSpeciesForLevel()` - Devolves species if level too low for evolution
- `GetEvolutionLevelForSpecies()` - Finds level required to evolve into species
- `IsSpeciesLegalAtLevel()` - Checks if species can exist at level
- `GetPreEvolution()` - Finds what evolves into given species
- `GetEvolutionOverride()` - Retrieves manual override for trade/stone evolutions
- `InvalidatePartyLevelCache()` - Clears cached party levels for new battle
- `CalculateWildScaledLevel()` - Calculates wild Pokémon level from config
- `CalculateWildScaledSpecies()` - Devolves wild Pokémon if needed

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
- Sets all 8 badges (for level cap)
- Party average = 35

**Scripts 2-7:** Scaling Tests
- Script 2 (Roxanne): Scale to level cap
- Script 3 (Brawly): Party average + 3
- Script 4 (Wattson): Party highest ± 2 variation
- Script 5 (Flannery): Party lowest + 5
- Script 6 (Norman): Party highest, with a minimum level 25, maximum level 50, ± 3 variation
- Script 7 (Winona): Evolution management test (level cap - 20)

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

### Performance Optimization

**Party Level Caching:**

Party level calculations are cached per battle to avoid redundant loops:

```c
static struct {
    u8 partyAverage;
    u8 partyHighest;
    u8 partyLowest;
    bool8 cached;
} sPartyLevelCache;
```

**Cache lifecycle:**
1. Invalidated at battle start (`firstTrainer == TRUE`)
2. First calculation stores all 4 values
3. Subsequent calls return cached values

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
4. Apply variation: random(0, levelVariation)
5. Clamp to min/max bounds
6. Validate species for level
7. Pass scaled level & species to CreateMon()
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
    .levelVariation = 0,
    .manageEvolutions = TRUE,
},
```

**Example 2: Random trainer with variation**
```c
[TRAINER_YOUNGSTER_JOEY] = {
    .mode = LEVEL_SCALING_PARTY_AVG,
    .levelAugmentAdd = -5,        // 5 levels below player
    .levelVariation = 3,          // Random 0-3 reduction
    .manageEvolutions = TRUE,
},
// Result: If party avg = 30, Joey will be 22-25
```

**Example 3: Elite Four with clamps**
```c
[TRAINER_SIDNEY] = {
    .mode = LEVEL_SCALING_PARTY_AVG,
    .levelAugmentAdd = 5,
    .levelVariation = 2,
    .minLevel = 55,
    .maxLevel = 75,
    .manageEvolutions = TRUE,
},
```

**Example 4: Using preset macros**
```c
[TRAINER_RIVAL] = LEVEL_SCALING_CONFIG_PARTY_HIGHEST,
```

**Example 5: Explicit opt-out**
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
2. Run Scripts 2-7 to test each scaling mode:
   - **Script 2:** All enemies level 100 (level cap)
   - **Script 3:** All enemies level 38 (party avg 35 + 3)
   - **Script 4:** Enemies level 58-60 (party high 60 ± 2)
   - **Script 5:** All enemies level 15, devolved species (party low 10 + 5)
   - **Script 6:** All enemies level 50 (clamped to max)
   - **Script 7:** All enemies level 50, devolved species (level cap 70 - 20)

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

**Edge Cases:**
- ✅ Empty party defaults to level 1
- ✅ All fainted party with excludeFainted=TRUE defaults to level 1
- ✅ Cache invalidation works between battles
- ✅ Double battles create scaled parties correctly

---

## ROM Impact

**Size:** ~25 KB added
- `level_scaling.c`: ~18 KB compiled
- `level_scaling_rules.h`: ~3 KB (sparse array)
- `level_scaling_evolution_overrides.h`: ~2 KB
- Other modifications: ~2 KB

**Memory:** 5 bytes RAM (party level cache)
- No save block modifications
- No additional flags or variables
- Zero save compatibility impact

**Performance:**
- Negligible for most modes (single party scan per battle)
- Cache prevents recalculation for each Pokémon in trainer party

---

## Credits

**Design & Implementation:** fisham33

**Inspiration:** ravepossum's trainer_level_scaling branch