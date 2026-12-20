# GrimWorld 40,000 - Talons of the Emperor [Unofficial Continuation]

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Unofficial Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.

![GrimWorld Talons of the Emperor](About/Preview.png)

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

## About

Talons of the Emperor brings the Adeptus Custodes and the Sisters
of Silence to the GrimWorld collection: their armour, shields,
weapons, workbenches, research and faction, and three Custodes
vehicles for Vehicle Framework.

This independently maintained unofficial continuation by
Harrow Krodarius preserves and restores the work of the
Original GrimWorld Team for RimWorld 1.7.

## Content

- Armour: Custodian Shield Host, Custodian Warden, Allarus
  Terminator, Castellan Plate, Blade Champion, Eye of the Emperor
  and Sister of Silence armour, with helmets and shoulder pads,
  recolourable through the three-channel colour mask.
- The Vanatari jump pack.
- Shields: the Praesidium Shield and the S-Captain Shield,
  with a melee parry.
- Melee weapons, ranged weapons and switchable spears and axes
  that change between melee and ranged modes, including the
  Guardian Spear, Castellan Axe and Adrathic and Pyrithite spears.
- The Magisterium Vexilla with its aura.
- An armour workbench and a weapon workbench.
- Research: Custodes fabrication, Custodian guard, Allarus
  terminator and Castellan.
- The Talons of the Emperor faction, pawn kinds and trader.

### Vehicles (with Vehicle Framework)

- **Caladius grav-tank:** twin iliastus accelerator cannon and
  twin lastrum bolt cannon. Upgrades swap them for a twin arachnus
  heavy blaze cannon or twin neutronium cascade projectors.
- **Dawn Eagle jetbike:** hurricane bolter.
- **Orion gunship:** heavy blaze cannons and bolt cannons.

Each vehicle's description lists its crew, armament, ammunition
and fuel, with links to the ammunition.

Shared resources come from Core Imperialis, and the colour masks,
parry, switchable weapons and auras come from GrimWorld Framework.

## Development Status

| Property | Status |
| --- | --- |
| Supported RimWorld version | 1.7 |
| Module version | 1.0.0 release candidate |
| Module type | Content-only active distribution |
| Local compilation | Not required |
| Repository organization | Complete |
| Technical migration validation | Passed within documented scope |
| Development integration | Technical validation and remote staging integration complete; release permissions remain under maintainer responsibility |
| Workshop release | Pending collection release readiness |

Historical RimWorld 1.5 and 1.6 files remain preserved but are
not actively maintained or newly validated.

## Requirements

| Dependency | Requirement |
| --- | --- |
| RimWorld 1.7 | Required |
| Vanilla Expanded Framework | Required |
| GrimWorld Framework | Required |
| Core Imperialis | Required |
| Harmony | Required through Framework |
| Angels of Death | Optional research integration |
| Vehicle Framework | Optional; adds the three vehicles |
| Combat Extended | Optional compatibility, including the vehicles |
| Save Our Ship 2 | Optional vacuum stats |

All three mod requirements are explicitly declared as module
dependencies.

Module release versions are informational and independently
maintained. No exact or minimum GrimWorld dependency version
restrictions are enforced by this module.

Package ID: `grimworld.talonOfTheEmperor`

## Installation

Install the maintained GrimWorld repositories inside the
RimWorld Mods directory.

Recommended foundational load order:

1. Harmony.
2. RimWorld and installed official expansions.
3. Vanilla Expanded Framework.
4. Vehicle Framework and Combat Extended, if used.
5. GrimWorld Framework.
6. Core Imperialis.
7. Angels of Death, if used.
8. Talons of the Emperor.

Use compatible development or release revisions of the collection.

Do not enable the original and continuation versions of the
same module simultaneously, as they retain the same package ID.

Back up existing saves before changing installed mod versions.

### Steam Workshop

The original Workshop publication identifier has been removed
from the continuation's active metadata.

No new continuation Workshop publication is announced here.

The initial collection-wide release belongs to Phase 02 and
remains subject to collection acceptance and applicable
redistribution permissions.

## RimWorld 1.7 Migration

### Repository Standardization

- Declared the Vanilla Expanded Framework dependency, which the
  original metadata did not list, and pointed the Framework and
  Core dependencies at the maintained repositories.
- Preserved the original package ID.
- Added native independent module version metadata.
- Removed the original Workshop publication identifier.
- Sorted the 1.7 definitions by definition type.
- Moved shared textures to Common/Textures and the vehicle
  textures to Common/Mods/Vehicles, loaded through loadFolders.xml.
- Moved the vehicles to 1.7/Mods/Vehicles, loaded only with
  Vehicle Framework.
- Added UTF-8/LF text rules and a standard .gitignore.

All relocated assets remain byte-identical.

### Vehicles

- The vehicle turret and engine sounds no longer use sound
  definitions from Angels of Death or Hammer of the Imperium.
- **Combat Extended:** Combat Extended has no vehicle patch for
  Talons and removes the GrimWorld non-CE vehicle ammunition, so
  the Talons turrets could not be reloaded with Combat Extended.
  The module now ships its own patches, one per vehicle in
  1.7/Mods/Vehicles/Patches/CE, that move every turret to Combat
  Extended ammunition. They also make the las turrets hit their
  targets and stop every second shot of a twin-barrelled turret
  from hitting the ground.
- **Caladius:** its main gun was a 400-damage laser labelled as a
  lasgun, although its description and turret art show the
  iliastus accelerator cannon. It is now the lore-accurate twin
  iliastus accelerator cannon (burst and rapid-fire modes), next
  to the twin lastrum bolt cannon, with the arachnus heavy blaze
  cannon and neutronium cascade projectors as upgrades. The
  upgrade turrets use placeholder art.
- The vehicle descriptions list crew, armament, ammunition and
  fuel, with ammunition links; the crew and fuel entries were
  corrected.

## Repository Structure

    Talons-of-the-Emperor/
    |-- 1.5/
    |-- 1.6/
    |-- 1.7/
    |   |-- Defs/
    |   |-- Mods/
    |   |   |-- SaveOurShip/
    |   |   `-- Vehicles/
    |   |       |-- Defs/
    |   |       `-- Patches/CE/
    |   `-- Patches/
    |-- About/
    |-- Common/
    |   |-- Mods/Vehicles/
    |   `-- Textures/
    |-- WeaponTweakData/
    |-- loadFolders.xml
    |-- BUILDING.md
    |-- CHANGELOG.md
    |-- LICENSE
    |-- NOTICE.md
    |-- README.md
    `-- ROADMAP.md

## Validation

### Original Runtime Baseline

The original module passed startup acceptance with no error
markers.

Run ID: `97885fc90f2f4dfa8074f9a0a1b9a0ad` (38 passed, 0 failed).

### Automated Runtime Acceptance

Using the same profile (Harmony, RimWorld and official
expansions, Vanilla Expanded Framework, Vanilla Expanded
Security, Vehicle Framework, GrimWorld Framework, Core
Imperialis and Talons of the Emperor), on the final tree:

| Validation | Result |
| --- | --- |
| Runtime checks | 42/42 |
| Detected error markers | 0 |
| Native process exit code | 0 |
| Fresh native game log | Collected |
| Protected distributions | Unchanged |
| Original saves and configuration | Unchanged |

Run ID: `47319d894dac453e95f84e7976989f23`.

### Manual Gameplay and Save Acceptance

Gameplay and save/reload checklists were completed in the
maintainer's full 365-mod list, including Combat Extended,
Vehicle Framework, Save Our Ship 2 and Angels of Death.

| Test scope | Result |
| --- | --- |
| Research and workbenches | Passed |
| Armour rendering and recolouring | Passed |
| Vehicles render, with their sounds | Passed |
| Vehicle turrets reload and hit with Combat Extended | Passed |
| Caladius weapons, fire modes and upgrades | Passed |
| Vehicle descriptions and ammunition links | Passed |
| Venatari jump pack | Passed |
| Save and reload | Passed |

The native Player.log from the last session contained no new
errors naming Talons of the Emperor content.

Manual gameplay observations are tester-reported. Technical
acceptance applies only to the tested distributions, profiles
and scenarios.

## Known Limitations

The following areas remain outside the completed migration scope:

- Combat Extended has no melee values for the Executioner
  Greatblade; planned for a later Combat Extended compatibility
  task.
- The Venatari jump pack can trigger a GrimWorld Framework error
  on landing (tracked in GrimWorld Framework).
- The Caladius upgrade turrets use placeholder art.
- Vehicle weapon balance across the collection is under review.
- Gameplay without Combat Extended.
- Broader third-party mod compatibility.
- Historical save compatibility outside the tested colony.
- Final collection-wide redistribution and release review.

## Development

Talons of the Emperor is content-only. No local C# compilation is
required. See [BUILDING.md](BUILDING.md) for development and
validation procedures and [CHANGELOG.md](CHANGELOG.md) for changes.

The shared technical functionality belongs in GrimWorld Framework.
Shared Imperial resources and definitions belong in Core Imperialis.

Talons of the Emperor owns the Custodes and Sisters of Silence
equipment, research, faction and vehicles.

See [ROADMAP.md](ROADMAP.md) for the module development scope.

## Credits and Licensing

Full credit for the original content belongs to the Original
GrimWorld Team and its respective contributors.

Original contributor names are preserved in [NOTICE.md](NOTICE.md).

The Original GrimWorld Team publishes its modules under Creative
Commons Attribution-NonCommercial-ShareAlike 4.0 International.

Material covered by that license remains subject to its terms.
Continuation adaptations of that material use the same license
to the extent that the maintainer holds the necessary rights.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

This does not establish blanket permission for third-party
assets, historical assemblies or underlying intellectual property.

## AI-Assisted Development

AI-assisted tools are used during development, including code analysis, troubleshooting, implementation assistance, documentation and testing.

All changes remain subject to maintainer review and appropriate validation. The maintainer remains responsible for development decisions and published releases.

AI assistance does not alter the ownership or attribution of original contributions.

## Project Links

- [Original Talons of the Emperor repository](https://github.com/GrimWorld-40-000/Talons-of-the-Emperor)
- [Original Workshop publication](https://steamcommunity.com/sharedfiles/filedetails/?id=3320940377)
- [Talons of the Emperor continuation](https://github.com/HarrowKrodarius/Talons-of-the-Emperor)
- [Migration task GW-009](https://github.com/HarrowKrodarius/Talons-of-the-Emperor/issues/1)
- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)
- [Angels of Death](https://github.com/HarrowKrodarius/Angels-of-Death)
- [Development Board](https://github.com/users/HarrowKrodarius/projects/2)
- [Collection roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/ROADMAP.md)
- [Collection compatibility](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/COMPATIBILITY.md)

## Disclaimer

This non-commercial community continuation is unofficial
and is not affiliated with, sponsored by or endorsed by the
Original GrimWorld Team, Ludeon Studios or Games Workshop.

Warhammer 40,000 and associated intellectual property belong
to their respective rights holders.

Public distribution remains subject to applicable permissions.

---

**Preserve. Restore. Modernize. Expand.**

*Unofficially continued by Harrow Krodarius.*
