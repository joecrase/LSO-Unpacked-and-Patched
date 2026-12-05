# `LSO_CustomSkillsPatch` — Feature, Compatibility & Architecture Overview

`LSO_CustomSkillsPatch` bridges **Language Skills Overhaul (LSO)** with **CustomSkillFramework (CSF)** (and optional **Archaeologists Guild** and **VillagerReactions**), migrating LSO's undead and beast pacification mechanics onto standalone custom skills while restoring vanilla skills, refining pacification/recruitment progression, and polishing UI and town interaction feedback.

---

## 1. Custom Skills & Vanilla Skill Restoration

### Migrated Custom Skills (Registered with `CustomSkillFramework`)
* **Necromancy (`LSO.Necromancy`)**
  * **Governing Stat:** Intelligence (`INT`)
  * **Advancement Multiplier:** `1.5x`
  * **Starting Values:** `5` (Misc) / `15` (Minor) / `20` (Major) / `30` (Primary)
  * **Guild Association:** Assigned to `"Archaeologists"` when Archaeologists Guild is detected.
  * **Scope (`UndeadCareerIndices`):** Career indices `15, 17, 18, 19, 23, 28, 30, 32, 33, 266, 273, 274, 277, 287` (covering vanilla & Enemy Expansion undead such as Skeleton, Zombie, Ghoul, Wraith, Ghost, Mummy, Vampire, Vampire Ancient, Lich, and Ancient Lich).
* **Animal Taming (`LSO.AnimalTaming`)**
  * **Governing Stat:** Personality (`PER`)
  * **Advancement Multiplier:** `1.5x`
  * **Starting Values:** `5` (Misc) / `15` (Minor) / `20` (Major) / `30` (Primary)
  * **Guild Association:** Assigned to `"Archaeologists"` when Archaeologists Guild is detected.
  * **Scope (`AnimalCareerIndices`):** Career indices `0, 3, 4, 5, 6, 20, 260, 262, 263, 264, 267, 278, 280, 281` (covering vanilla & Enemy Expansion beasts/animals such as Rat, Giant Bat, Grizzly Bear, Sabretooth Tiger, Spider, Slaughterfish, Giant Scorpion, Boar, Wolf, and Dog).

### Un-Merging "Sylvan Tongue" & Restoring Vanilla Skills
* **Text & Description Restoration (`LSO_TextProviderRestore`):** Unwraps LSO's `LanguageSkillsOverhaulTextProvider` to restore original vanilla `TEXT.RSC` records (`1392, 4433, 4769, 1387, 4431, 4767, 1365, 4434, 4770`) and skill names for **Nymph**, **Spriggan**, and **Centaurian** (`Sylvan Tongue` is suppressed).
* **Isolated XP & Roll Routing (`LSO_CustomSkillBridge` & `LSO_CreatureClassifier`):**
  * Raycasts up to `76.8f` units with a `1.0s` sticky domain window and caches CSF skill queries for `0.15s` to minimize overhead.
  * Maps **Undead** (`Necromancy` via `Skills.Nymph`), **Animals** (`Animal Taming` via `Skills.Spriggan`), **Vanilla Nymph** (`CareerIndex == 10` via `Skills.Centaurian`), and **Vanilla Spriggan** (`CareerIndex == 2` via `Skills.Centaurian`), while passing other monsters through `EnemyEntity.GetLanguageSkill()` and humanoids (`EntityTypes.EnemyClass`) through **Streetwise** (career indices `5, 7–11, 384, 387–389, 392–396`) or **Etiquette**.
  * Intercepts LSO's `SkillUses` increments on `Nymph`, `Spriggan`, and `Centaurian`, refunds the placeholder skill uses, and forwards exact tallies (`+3` pass, `+1` fail/conversation) to **Necromancy**, **Animal Taming**, **Nymph**, or **Spriggan** with zero cross-skill XP leakage.
  * Rewrites LSO's Unity log strings (`LSO_LogFilter`) so console logs accurately display `using Animal Taming skill`, `using Necromancy skill`, `using Nymph skill`, or `using Spriggan skill`.

---

## 2. Two-Tier Pacification & Befriending System

### Neutral vs. Friendly (`PlayerAlly`) Attitude Threshold (`MinFriendlyPacifySkill`)
* **Passive / Auto-Pacification (`LSO_PacificationMath`):**
  * Registers four custom auto-pacify rules with `CustomSkillFramework` (`LSO.AutoPacify.Necromancy`, `LSO.AutoPacify.AnimalTaming`, `LSO.AutoPacify.Streetwise`, and `LSO.AutoPacify.Etiquette`), all gated by `MinAutoPacifySkill` (default `50`).
  * Humanoid auto-pacify rules (`Streetwise` / `Etiquette`) require `HumanoidAutoPacify = true`, LSO's auto-pacify enabled, and `EnableStreetwiseAndEtiquettePacification = true`, and automatically skip guards (`MobileEnemy.ID == 146`) unless `CanPacifyGuards = true`. Fail tallies award `+1` use when `LevelStreetwiseAndEtiquetteOnPacifyAttempt = true` (or `0` when false); Necromancy and Animal Taming always award `+3` on success and `+1` on failure.
  * Passive auto-pacification **always** leaves creatures **Neutral** (`EnemyMotor.IsHostile = false` while retaining their original faction `MobileTeams`), preventing free bodyguards on sight and avoiding same-faction infighting.
* **Active Click-Pacification (`LSO_PacifiedBehaviorHandler`):**
  * **Below `MinFriendlyPacifySkill` (default `75`):** Restores the creature's original faction team (`IsHostile = false`) and clears all `EnemySenses` target locks (`onlySameTeam: false`) so nearby allies never turn on it.
  * **At or above `MinFriendlyPacifySkill` (`75+`):** Promotes the creature to `MobileTeams.PlayerAlly` (Friendly non-follower) and clears mutual same-team `PlayerAlly` target locks (`onlySameTeam: true`) so groups of newly pacified creatures immediately stop fighting each other.

### Conversation Menu `"Befriend"` Option (`LSO_ConversationMenuHook`)
* Injects a **`"Befriend"`** option directly above `"Goodbye"` when conversing with a **Neutral** (`!IsHostile`, non-`PlayerAlly`, non-follower, non-betrayed) creature if your true live skill meets `MinFriendlyPacifySkill` (default `75`).
* **Intermediate `"Befriend"` Roll Formula:**
  * Sits between flat initial pacification and full follower recruitment by applying a creature toughness penalty:
    $$\text{ToughnessPenalty} = \max\bigl(0,\; (\text{EnemyLevel} - \text{PlayerLevel}) \times 2\bigr) + \left\lfloor\frac{\text{EnemyMaxHP}}{15}\right\rfloor$$
  * **Archaeologists Math (`0..129`):** $\max(5,\; \text{ArchChance} - \text{ToughnessPenalty})$
  * **Standard LSO Math (`0..199`):** $\max(5,\; \text{LsoChance} - \text{ToughnessPenalty})$
  * **Outcome:** Promotes to `MobileTeams.PlayerAlly` and awards **`+3` skill uses** on success; keeps Neutral (one attempt per creature) and awards **`+1` skill use** on failure.

### Upgraded `"Follow Me"` Recruitment Formula
* Intercepts LSO's `"Follow Me"` dialogue option (`ConversationDiceRolls = true`, when `followerCount <= 3`) to reward already-friendly creatures and account for creature toughness and Luck:
  $$\text{RawChance} = \text{LiveSkill} + \left\lfloor\frac{\text{PER}}{2}\right\rfloor + \left\lfloor\frac{\text{LUC} - 50}{5}\right\rfloor + \text{CompBonus} + \text{FriendlyBonus} - \text{PartyPenalty} - \text{ToughnessPenalty}$$
  * **Friendly Bonus:** `+20` when `Enemy.Team == MobileTeams.PlayerAlly` (`+0` if Neutral)
  * **Toughness Penalty:** $\max(0,\; (\text{EnemyLevel} - \text{PlayerLevel}) \times 3) + \lfloor\text{EnemyMaxHP} / 12\rfloor$
  * **Party Size Penalty:** `0` (0 followers), `-30` (1), `-45` (2), `-60` (3)
  * **Roll:** `Random(0, 180) < max(5, RawChance)` (awards `+1` skill use to the true custom or vanilla language skill).
  * **Outcome:** On success, temporarily sets `LanguageSkillsOverhaulMod.BypassSkillChecks = true` for that frame so LSO recruits the follower cleanly. On failure, closes the picker, sets `ConversationHistory.JoinPartyFailed = true`, and displays a tailored failure popup (`"<Enemy> sneers at you."` for Streetwise, `"<Enemy> scoffs at you."` for Etiquette, or `"<Enemy> doesn't understand you."` for creature languages, plus `"(<Skill> skill check failed)"` when `DisplaySkillRequirements` is enabled).

### Betrayal & Anti-Re-Pacification Lockout
* Scans active enemies every `0.5s` (via `ActiveGameObjectDatabase`) and tracks any pacified or befriended creature that later turns hostile (`motor.IsHostile == true`) in `betrayedEnemyIds`, locking its `ConversationHistory.PacifyAttempts = 999` whenever targeted so players cannot repeatedly re-pacify enemies they attacked.

---

## 3. Mod Compatibility

### Archaeologists Guild (`LSO_ArchaeologistsCompat` — Optional)
* **Unified Pacification Math (`OverridePacification = true`):**
  * Overrides `FormulaHelper`'s `CalculateEnemyPacification` so passive auto-pacification uses Archaeologists' exact formula (`Skill + (PER-50)/5 + (LUC-50)/5 + Sheathed(+10/-25) + ComprehendLanguages(+20)` vs. `130`, or `(Skill-20) + (PER-55)/3 + (INT-55)/3 + (LUC-50)/5 + ...` for Etiquette/Streetwise).
  * Dynamically computes equivalent temporary skill/Personality inputs during active click-pacification (`SyncSkillModifiersForTarget`) so LSO's `0..199` roll matches Archaeologists' exact `0..129` win probability.
  * Restores temporary stat/skill overrides every `LateUpdate` and whenever `DaggerfallCharacterSheetWindow` (`F5`) is open so the Character Sheet always displays true stats and active spell/enchantment modifiers.
* **Guild Progression & Training:** Registers `Necromancy` and `Animal Taming` with the `"Archaeologists"` guild in CSF so both appear at Archaeologist trainers (respecting the guild's `PermanentIntelligence` language cap) and count toward guild rank advancement.

### `VillagerReactions` & `CityWatch` Guard Protection (`LSO_VillagerReactionsCompat` — Optional)
* **Sweep Cadence & Conditions:** Runs every `0.2s` whenever `PlayerEntity.CrimeCommitted == Crimes.None` and `!player.IsInBeastForm`.
* **Prevents False Villager Panic:** When `VillagerReactions` is detected, clears `EnemySenses.HasEncounteredPlayer` and `DetectedTarget` on recruited `enemyFollowers` and non-hostile pacified creatures (`!motor.IsHostile`) so `GameManager.AreEnemiesNearby(resting: true)` does not trigger false villager panic or guard spawns while walking through town.
* **Protects Followers & Pacified Creatures From Guards:** Clears mutual `EnemySenses` `Target` and `SecondaryTarget` locks between town guards (`MobileTeams.CityWatch`, `MobileTypes.Knight_CityWatch`, ID `385`, or `PlayerAlly` Knights) and recruited followers or pacified creatures while preserving normal guard and villager reactions when a hostile enemy attacks or the player commits a crime.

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
