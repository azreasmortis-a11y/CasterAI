# CasterAI: modder guide

Release 0.4.0, behavior schema 1. Full Russian equivalent: [MODDERS_RU.md](MODDERS_RU.md).

## 1. Settings location

After installation, behavior settings live at `<game>\sfsf\CasterAI_Behavior.ini`, next to `CasterAI.sfm`. Main switches, diagnostics and profile lists remain in `CasterAI.ini`. Files are read at startup; loading a save does not reload them. Fully exit and restart the game after editing.

An empty behavior file adds no explicit rules: verified original templates use built-in profiles; new and modified units retain native personal actions. A missing, unreadable or invalid file also adds no rules; partial sets are never applied. Back up your INIs before replacing settings.

Manual orders take precedence. Settings do not change an accepted cast or supply missing abilities or mana. New spell mechanics require a corresponding game handler. Ownerless figures (owner=0) do not use explicit rules from this file. Single-player is supported.

## 2. Minimal file and identifiers

```ini
[Behavior]
SchemaVersion=1

[Unit:60000]
Role=Caster

[UnitSpell:60000:2]
AutoCast=Both
MaxTargetHPPercent=70
```

`60000` is an illustrative **creature template ID** (`unit_data_id`) from your mod, not the index of a particular figure on a map. `2` is the Healing **spell line**, not the resource ID of a particular spell rank. In original data, Healer 547 has resource spell 261 on line 2: use `[UnitSpell:547:2]`, not `:261`. Wanderer 1230 has resource 323 on line 15. Check your mod's data because these assignments can change.

In a GameData editor, find the Creature ID, assigned spells and Spell Line field. The package also provides a Python 3.9+ lookup tool. Run from the game directory:

```bat
python CasterAI\tools\inspect_units.py "D:\Games\SpellForce\data\GameData.cff" --unit 547 --unit 1230
```

It reads data without changing it and prints JSON containing `unit`, names, equipment, `resource_spell_id`, `line`, ability range and native rangedness. Omit `--unit` to list all templates. It supports the SpellForce 1.61 table format; other container formats need their own editor. The printed hash is informational and is not a GameData admission requirement.

## 3. Syntax and inheritance

Use UTF-8 with or without BOM. LF and CRLF, empty lines and full-line comments beginning with `;` or `#` are supported. Trailing comments after a value are not supported: put comments on their own lines. ASCII section names, keys and enum values are case-insensitive. Do not quote values. IDs and numeric values are unsigned decimal integers.

Exactly one `[Behavior]` section with `SchemaVersion=1` is required. `[Unit:ID]` supplies template defaults; `[UnitSpell:ID:LINE]` specializes one line. ID and LINE range from 1 to 65535. One section per ID or ID/LINE pair is allowed. Duplicates, unknown keys and invalid values reject the entire file. `001` and `1` are the same ID.

Resolution order is built-in behavior → `[Unit]` → `[UnitSpell]`. A missing field or `Default` inherits the previous value. `Default` in UnitSpell **does not reset** a Unit value. To remove a Unit-level `TargetMelee=UnderAttack` requirement for one line, explicitly use `TargetMelee=Any`.

Limits: 256 KiB per file, 1024 bytes per line excluding its ending, 512 Unit sections and 2048 UnitSpell sections. Errors never load a partial set. Section order does not affect resolution.

## 4. Combat role

| Unit-only key | Values | Effect |
| --- | --- | --- |
| Role | Default, Caster, Battle | Caster protects against automatic physical pursuit while retaining supported contact self-defense. Battle restores ordinary physical initiative. |

The role does not change weapons, range, available spells or formation position. For an ordinary owned unit, an explicit role takes precedence over INI lists. Rune heroes prioritize actual main-hand equipment: an ordinary weapon keeps the physical role; an empty hand or recognized sphere permits caster protection when `ProtectSpellOnlyHeroes=1`.

New and modified templates retain native personal actions and spell scoring. A matching ID alone is insufficient for a built-in profile. Changes to the creature, stats, skills, equipment or assigned abilities can invalidate that profile. Changes to assigned spell effects, mana, timing or range also count; unrelated GameData records do not. Set an explicit profile to configure your own behavior.

`[Unit:ID] Policy=Native` preserves personal native combat, spell handling and formation rank, and overrides every other key for that unit. Mixed groups still coordinate their shared movement order. `Policy=CasterAI` deliberately enables standard CasterAI combat algorithms. `Policy=Default` uses verified built-ins. Role and concrete combat keys opt into their applicable combat policy; UnitSpell-only rules apply to their line. FormationRole/FormationRange alone never opt into combat. Empty sections and Default values do not enable unknown units. Policy is forbidden in UnitSpell.

Main-INI unit lists only apply inside an admitted combat profile. Use the separate behavior file for new/modified templates. Rune heroes retain their separate known-equipment policy; unknown spheres are not guessed. Policy=Native wins for any configurable hero template ID.

## 5. Autocast, conditions and recipients

Every key below is allowed in Unit and UnitSpell. Every field also accepts `Default`.

| Key | Values | Practical effect |
| --- | --- | --- |
| AutoCast | Off, Combat, Peace, Both | Off blocks a new automatic cast; Combat requires local combat contact; Peace requires its absence; Both permits either state. Other eligibility checks still apply. |
| PriorityRank | 1..128 | Final positive rank of an eligible spell. Lower wins. A recipient is selected before the rank override. Rejection and zero usefulness are never turned into permission. |
| MinCasterManaPercent | 0..100 | Additional inclusive lower bound on caster mana fraction. Actual spell cost is checked separately. |
| MaxTargetHPPercent | 1..100 | Recipient HP fraction must be at or below this inclusive bound. Healing usefulness is still checked. |
| TargetMelee | Any, UnderAttack, Attacking, Engaged | Any removes the additional melee requirement; UnderAttack requires an incoming attack; Attacking requires an outgoing attack; Engaged accepts either. |
| BlockWhileCasterInMelee | Yes, No | Yes blocks a new automatic cast during confirmed caster melee. No removes the corresponding policy veto, including the busy-Paladin Dexterity veto. It does not interrupt an action or override a manual order. |
| TargetPreference | LowestHealth, Nearest, MostMeleeAttackers | Prefer HP fraction, distance, or the highest count of confirmed melee attackers. Ineligible recipients are discarded first. |
| SkipExistingEffect | Yes, No | Yes adds a filter for an active effect on the same line. No removes the additional AI filter while preserving spell restrictions, native vetoes and reservations from accepted casts. |
| ApproachExtraCells | 0..32 | Additional approach budget beyond actual cast range for supported single-target spells. Zero disables that approach. It does not increase ability range. |

Combat contact uses the caster's available list of living eligible enemies and confirmed current attacks. A nearby enemy alone does not mean a shield recipient is under melee attack. Confirmation requires hostile relations, an actual physical attack job and valid weapon distance. Ranged fire, walking toward an enemy and stale targets do not satisfy TargetMelee.

When an explicit preference ties, usefulness, distance and a stable ID resolve the tie. `PriorityRank` compares spells; `TargetPreference` compares eligible recipients. Healing is reserved after engine acceptance, so several healers account for healing already assigned.

For single-target spells, recipient conditions apply to the target. For group support, they apply to every candidate in the plan, including the caster when the effect can affect them. For point-only spells, `MaxTargetHPPercent`, `TargetMelee` and `SkipExistingEffect` are incompatible: the candidate is rejected with a diagnostic. Priority, mana and autocast mode work for point spells; a figure preference does not select a point.

`ApproachExtraCells` supports approach for single-target spells. It does not create approach for areas, auras or self-centered abilities. Native pathfinding and cancellation on new orders remain. Approach is limited to 100 ticks total and 30 ticks without progress; one tick is 100 ms. For Battle, an already useful attack takes precedence. Without an explicit value, the supported approach budget is 8.

## 6. Working examples

Each INI in [examples](examples) is standalone. Copy the required sections into the installed file, replace illustrative IDs and retain one Behavior section. The unit must already possess the ability.

**Healer, ID 60000, Healing line 2:** [healer.ini](examples/healer.ini). Caster; Both; rank 10; mana at least 25%; HP at most 70%; LowestHealth; approach 6. With 200 maximum mana, 50 mana meets the percentage bound, but a spell costing 60 remains unaffordable. HP 70/100 passes; 71/100 does not. A 60/200 recipient beats 40/100 because 30% is lower than 40%. A wound fully covered by another accepted heal does not create a useful new cast.

**Mage, ID 60001, single-target line 1:** [mage.ini](examples/mage.ini). Combat; rank 30; Nearest; block while the caster is in melee; approach 0. Choose the nearest eligible enemy. A target beyond real cast range does not become eligible through its rank. Another eligible spell with rank 10 beats rank 30.

**Paladin 542, Dexterity line 116:** [paladin.ini](examples/paladin.ini). Combat; Engaged; MostMeleeAttackers; SkipExistingEffect=Yes; BlockWhileCasterInMelee=Yes; approach 0. A recipient with two attackers beats one with a single attacker; a matching active effect excludes a repeat selection. Use a separate section for upgraded Paladin 1226. `No` for BlockWhileCasterInMelee removes the busy policy veto while preserving accepted jobs and manual orders.

**Upgraded Wanderer 1230, IceShield line 15:** [wanderer.ini](examples/wanderer.ini). Both; Any; SkipExistingEffect=Yes; approach 0. Any permits shield consideration before the incoming melee attack required by the built-in policy. Other conditions remain. UnderAttack requires incoming melee; Attacking requires outgoing melee; Engaged accepts either.

**Illustrative hybrid 60015:** [hybrid.ini](examples/hybrid.ini). Role=Battle retains physical initiative; FormationRole=Support places it behind pure fighters; Healing line 2 is considered up to 50% HP without additional approach. To protect an armed mage from pursuit, change Role to Caster independently of its formation role.

## 7. GroupMove and new units

GroupMove coordinates group formations without changing creature or weapon records in GameData. Formation position and personal combat role are configured independently.

| Unit-only key | Values | Effect |
| --- | --- | --- |
| FormationRole | Default, Melee, Support, Shooter, Caster, Native | Melee=100, Support=90, Caster=37. Shooter uses range for ordering. Native retains the template's original value. |
| FormationRange | 1..65535 or Default | Range used for Shooter ordering. Does not change weapons, combat or spell range. Without a range, an explicit Shooter falls back to the template's native rangedness if no actual ranged weapon is available. |

Values above 50 belong to the outer ring/front roles. Shooter computes `clamp(66-2*R, 0, 50)`: R=8 → 50, R=12 → 42, R=15 → 36, R=33 → 0. The value determines order, not spacing in cells. Caster=37 precedes an R=15 shooter and follows an R=14 shooter.

Without an explicit FormationRole, only a verified unchanged vanilla template retains the built-in formation order. New and modified templates keep Native regardless of recognizable magic or weapons. An explicit Shooter may use its actual valid ranged weapon or FormationRange. Formation settings and combat settings are independent.

A group with at least one verified or explicitly configured CasterAI formation member coordinates the shared order for every member. Undefined, modified and explicitly Native companions retain their own native formation rank without cancelling other members' layout. This applies to ordinary moves, final route placement and whole-formation centre/route control. Personal combat/spell admission is unchanged. Entirely unmanaged groups delegate to native handlers.

## 8. Combining settings from several mods

One file is loaded, with no profile directory or automatic merge. Back up your copy. Retain one Behavior section. Merge all keys for one ID into one Unit section and all keys for one ID/LINE pair into one UnitSpell section. Resolve conflicting values manually; there is no filename-based priority. If mods reuse the same ID for different units, their data also needs coordination.

Modified GameData and foreign SFM modules are admitted. A mod changing the same code sites or handlers can disable the affected CasterAI mechanism. EXE and SFSF requirements are listed below. Extraction does not merge INIs automatically.

## 9. Validation and diagnostics

Run from the game directory:

```bat
CasterAI\tools\check_behavior.exe "D:\Games\SpellForce\sfsf\CasterAI_Behavior.ini"
```

Exit code 0 means valid syntax; 1 means a schema/value error; 2 means a file-reading or command-usage error. The checker uses the same C++ parser as the module but does not establish that IDs and abilities exist in the game. Example: `VALID schema=1 units=1 spells=1`. Errors report `line` and `reason`.

An invalid INI cancels every explicit rule in that file: verified originals use built-in profiles; other units retain native personal actions.

Set `Diagnostics=1`, restart and inspect the SFSF log at the location selected by your SFSF installation. Look for `BEHAVIOR_READY` with section counts, `BEHAVIOR_REJECTED` with an error line, or `BEHAVIOR_DEFAULT` for a missing/unreadable file. `HOOK_REFUSED`/`HOOKS_READY` explain native hook admission. `CANDIDATE`, `WANDERER_ICE`, `PALADIN_DEX`, `BENEF_EVAL`, `GROUP_BUFF_EVAL` describe decisions and rejection. Diagnostics are rate-limited; `SUPPRESSED` means repeated events were omitted.

After configuring a unit, test in single-player: orders during autocast, choosing between wounded targets, several healers working together and group movement. For HP and mana thresholds, check values on both sides of the configured percentage.

Restart the game completely after changing GameData. Unsupported or damaged data formats disable automatic built-in profile recognition; explicit INI rules remain available.


## Compatibility

Requires SpellForce Platinum with **SpellForce.exe 1.61.11213** and the included official SFSF 5.0.2-RC. The original EXE and its audited 4GB-patched counterpart are accepted; the patch is optional. Support is restricted to the two exact file hashes.

SHA-256 of the 4GB-patched variant:

```text
ac2558fbd93dd478db7c699184affbeb66a044f320a1785f6b40f77f74b84610
```

Check the file from the game folder in PowerShell:

```powershell
Get-FileHash .\SpellForce.exe -Algorithm SHA256
```

The archive neither contains nor modifies the game executable. Component licenses and authors are listed in `THIRD_PARTY_NOTICES.txt`. Corresponding source is supplied separately as `CasterAI_0.4.0_Sources.zip`.
