# `LSO_CustomSkillsPatch` — Feature, Compatibility & Architecture Overview

`LSO_CustomSkillsPatch` bridges **Language Skills Overhaul (LSO)** with **CustomSkillFramework (CSF)** (and optional **Archaeologists Guild** and **VillagerReactions**), migrating LSO's undead and beast pacification mechanics onto standalone custom skills while restoring vanilla skills, refining pacification/recruitment progression, and polishing UI and town interaction feedback.

---

## 1. Custom Skills & Vanilla Skill Restoration

### Migrated Custom Skills (Registered with `CustomSkillFramework`)
* **Necromancy (`LSO.Necromancy`)**
  * **Governing Stat:** Intelligence (`INT`)
  * **Advancement Multiplier:** `1.5x`
  * **Starting Values:** `5` (Misc) / `15` (Minor) / `20` (Major) / `30` (Primary)
  * **Scope:** All vanilla & Enemy Expansion undead career indices (`Skeleton`, `Zombie`, `Ghoul`, `Wraith`, `Ghost`, `Mummy`, `Vampire`, `Vampire Ancient`, `Lich`, `Ancient Lich`, etc.).
* **Animal Taming (`LSO.AnimalTaming`)**
  * **Governing Stat:** Personality (`PER`)
  * **Advancement Multiplier:** `1.5x`
  * **Starting Values:** `5` (Misc) / `15` (Minor) / `20` (Major) / `30` (Primary)
  * **Scope:** All vanilla & Enemy Expansion beasts/animals (`Rat`, `Giant Bat`, `Grizzly Bear`, `Sabretooth Tiger`, `Spider`, `Slaughterfish`, `Giant Scorpion`, `Boar`, `Wolf`, `Dog`, etc.).

### Un-Merging "Sylvan Tongue" & Restoring Vanilla Skills
* **Text & Description Restoration (`LSO_TextProviderRestore`):** Unwraps LSO's `TextProvider` to restore original vanilla `TEXT.RSC` records and skill names for **Nymph**, **Spriggan**, and **Centaurian** (`Sylvan Tongue` is removed).
* **Isolated XP & Roll Routing (`LSO_CustomSkillBridge`):**
  * Intercepts LSO's `SkillUses` increments on `Nymph` (undead targets), `Spriggan` (animal targets), and `Centaurian` (vanilla Nymph/Spriggan targets), refunds the placeholder skill uses, and forwards exact tallies (`+3` pass, `+4` fail, `+1` conversation) to **Necromancy**, **Animal Taming**, **Nymph**, or **Spriggan** with zero cross-skill XP leakage.
  * Rewrites LSO's Unity console/HUD log strings (`LSO_LogFilter`) so logs accurately display `using Animal Taming skill`, `using Necromancy skill`, `using Nymph skill`, or `using Spriggan skill`.

---

## 2. Two-Tier Pacification & Befriending System

### Neutral vs. Friendly (`PlayerAlly`) Attitude Threshold (`MinFriendlyPacifySkill`)
* **Passive / Auto-Pacification (`LSO_PacificationMath`):**
  * Registers custom auto-pacify rules with `CustomSkillFramework` for **Necromancy**, **Animal Taming**, and optional **Humanoid Auto-Pacify** (`Streetwise` / `Etiquette`), gated by `MinAutoPacifySkill` (default `50`).
  * Passive auto-pacification **always** leaves creatures **Neutral** (`EnemyMotor.IsHostile = false` while retaining their original faction `MobileTeams`), preventing free bodyguards on sight and avoiding same-faction infighting.
* **Active Click-Pacification (`LSO_PacifiedBehaviorHandler`):**
  * **Below `MinFriendlyPacifySkill` (default `75`):** Restores the creature's original faction team (`IsHostile = false`) and clears same-frame `EnemySenses` target locks so nearby allies never turn on it.
  * **At or above `MinFriendlyPacifySkill` (`75+`):** Promotes the creature to `MobileTeams.PlayerAlly` (Friendly non-follower) and clears mutual `PlayerAlly` target locks so groups of newly pacified creatures immediately stop fighting each other.

### Conversation Menu `"Befriend"` Option (`LSO_ConversationMenuHook`)
* Injects a **`"Befriend"`** option directly above `"Goodbye"` when conversing with a **Neutral** (`!IsHostile`, non-`PlayerAlly`, non-follower) creature if your true live skill meets `MinFriendlyPacifySkill` (default `75`).
* **Intermediate `"Befriend"` Roll Formula:**
  * Sits between flat initial pacification and full follower recruitment by applying a creature toughness penalty:
    \[\text{ToughnessPenalty} = \max\bigl(0,\; (\text{EnemyLevel} - \text{PlayerLevel}) \times 2\bigr) + \left\lfloor\frac{\text{EnemyMaxHP}}{15}\right\rfloor\]
  * **Archaeologists Math (`0..129`):** \(\max(5,\; \text{ArchChance} - \text{ToughnessPenalty})\)
  * **Standard LSO Math (`0..199`):** \(\max(5,\; \text{LsoChance} - \text{ToughnessPenalty})\)
  * **Outcome:** Promotes to `MobileTeams.PlayerAlly` and awards **`+3` skill uses** on success; keeps Neutral (one attempt per creature) and awards **`+1` skill use** on failure.

### Upgraded `"Follow Me"` Recruitment Formula
* Intercepts LSO's `"Follow Me"` dialogue option (`ConversationDiceRolls = true`) to reward already-friendly creatures and account for creature toughness and Luck:
  \[\text{RawChance} = \text{LiveSkill} + \left\lfloor\frac{\text{PER}}{2}\right\rfloor + \left\lfloor\frac{\text{LUC} - 50}{5}\right\rfloor + \text{CompBonus} + \text{FriendlyBonus} - \text{PartyPenalty} - \text{ToughnessPenalty}\]
  * **Friendly Bonus:** `+20` when `Enemy.Team == MobileTeams.PlayerAlly` (`+0` if Neutral)
  * **Toughness Penalty:** \(\max(0,\; (\text{EnemyLevel} - \text{PlayerLevel}) \times 3) + \lfloor\text{EnemyMaxHP} / 12\rfloor\)
  * **Party Size Penalty:** `0` (0 followers), `-30` (1), `-45` (2), `-60` (3)
  * **Roll:** `Random(0, 180) < max(5, RawChance)` (awards `+1` skill use to the true skill; cleanly pops the picker and marks `JoinPartyFailed = true` on failure).

### Betrayal & Anti-Re-Pacification Lockout
* Tracks any pacified or befriended creature that later turns hostile (`motor.IsHostile == true`) in `betrayedEnemyIds` and locks its `ConversationHistory.PacifyAttempts = 999`, preventing players from repeatedly re-pacifying enemies they attacked.

---

## 3. Mod Compatibility

### Archaeologists Guild (`LSO_ArchaeologistsCompat` — Optional)
* **Unified Pacification Math (`OverridePacification = true`):**
  * Overrides `FormulaHelper`'s `CalculateEnemyPacification` so passive auto-pacification uses Archaeologists' exact formula (`Skill + (PER-50)/5 + (LUC-50)/5 + Sheathed(+10/-25) + ComprehendLanguages(+20)` vs. `130`, or `(Skill-20) + (PER-55)/3 + (INT-55)/3 + (LUC-50)/5 + ...` for Etiquette/Streetwise).
  * Dynamically computes equivalent temporary skill/Personality inputs during active click-pacification so LSO's `0..199` roll matches Archaeologists' exact `0..129` win probability.
  * Automatically clears temporary stat/skill overrides whenever `DaggerfallCharacterSheetWindow` (`F5`) opens so the Character Sheet always displays true stats and active spell/enchantment modifiers.
* **Guild Progression & Training:** Registers `Necromancy` and `Animal Taming` with the `"Archaeologists"` guild in CSF so both appear at Archaeologist trainers (respecting the guild's `PermanentIntelligence` language cap) and count toward guild rank advancement.

### `VillagerReactions` & `CityWatch` Guard Protection (`LSO_VillagerReactionsCompat` — Optional)
* **Prevents False Villager Panic:** When `VillagerReactions` is active and the player has no active crime (`CrimeCommitted == Crimes.None`) and is not in Beast Form, clears `EnemySenses.HasEncounteredPlayer` on recruited `enemyFollowers` and non-hostile pacified creatures so `GameManager.AreEnemiesNearby(resting: true)` does not trigger false villager panic or guard spawns while walking through town.
* **Protects Followers & Pacified Creatures From Guards:** Periodically clears mutual `EnemySenses` target locks between `CityWatch` / allied town guards and recruited `enemyFollowers` or pacified creatures while `CrimeCommitted == Crimes.None`, while preserving normal guard and villager reactions when a hostile enemy attacks or the player commits a crime.

---

## 4. UI & Quality-of-Life Polish

* **HUD Inspect Popup Filtering (`LSO_InspectPopupFilter`):**
  * Outside `Info` mode, suppresses redundant `"You see a <Enemy>."` HUD popups when clicking creatures to pacify or talk.
  * Inside `Info` (Inspect) mode, preserves `"You see a <Enemy>."` while stripping LSO's `"<Enemy> is no longer interested."` spam.
* **Clean Multi-Line Failure Popups:** Formats `"Follow Me"` check failure messages as multi-line `string[]` arrays for `DaggerfallUI.MessageBox`.
* **Settings Guardrail & Debug Command:**
  * Warns on startup if LSO's `LanguageSkillsRebalance` is disabled.
  * Adds the `lso_patch_debug [on|off]` console command for detailed `[LSO_CustomSkillsPatch][TRACE]` diagnostics.

---

## 5. Mod Settings (`modsettings.json`)

| Section | Key | Default | Description |
| :--- | :--- | :---: | :--- |
| `AutoPacification` | `MinAutoPacifySkill` | `50` | Minimum live language, taming, or necromancy skill required for automatic pacification attempts (`0` = no minimum). |
| `AutoPacification` | `MinFriendlyPacifySkill` | `75` | Minimum live skill required for actively pacified or befriended enemies to become `PlayerAlly` instead of staying Neutral (`0` = always friendly). |
| `AutoPacification` | `HumanoidAutoPacify` | `false` | Allows `Etiquette` and `Streetwise` to automatically pacify humanoid enemies on sight (respects LSO's auto-pacify, speech, guard, and minimum skill settings). |
