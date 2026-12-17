# GrimWorld 40,000 - Talons of the Emperor [Unofficial Continuation]

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.

![GrimWorld Talons of the Emperor](About/Preview.png)

![RimWorld](https://img.shields.io/badge/RimWorld-1.7_Target-orange)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)

## About

Talons of the Emperor is a content module for the GrimWorld 40,000
collection, focusing on the Adeptus Custodes and Sisters of Silence.

This is an independently maintained unofficial continuation by
**Harrow Krodarius**, based on the original GrimWorld team's work.

The continuation aims to preserve existing content, restore functionality,
improve compatibility and support future RimWorld versions where feasible.

The initial priority is restoring existing functionality before
introducing major new gameplay systems or content expansions.

## Module Content

The module includes content related to:

- Adeptus Custodes.
- Sisters of Silence.
- Custodian Shield Host armor.
- Custodian Warden armor.
- Allarus Terminator armor.
- Castellan Plate.
- Blade Champion equipment.
- Custodian weapons, shields and equipment.
- Apparel color customization and faction palettes.

Existing content will be reviewed during the module migration.

## Supported Versions

| RimWorld Version | Status |
| --- | --- |
| 1.7 | Development target; isolated maintenance underway |
| 1.6 and earlier | Historical versions retained; not actively maintained |
| Future versions | Planned on a best-effort basis |

The complete RimWorld 1.7 migration has not yet been performed.

## Changes in This Continuation

### Custodian Shield Host Armor

An issue was identified during Framework apparel painter testing
where Custodian Shield Host armor could not be painted correctly.

The armor contained body-type-specific mask textures, but lacked
the body-independent variants requested by the existing renderer.

The underlying directional armor textures were confirmed to be
identical to their Male body-type equivalents.

The following missing mask variants have been restored:

- CGuard_torso_mask1_south.png
- CGuard_torso_mask1_north.png
- CGuard_torso_mask1_east.png

The restored masks are identical copies of the corresponding
original Male mask textures.

No original artwork has been replaced or modified.

The restored textures have passed in-game verification.

## Requirements

- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)

Additional dependencies and version-specific requirements will
be reviewed during the module migration.

Combat Extended compatibility will be reviewed and maintained
where reasonably possible.

Future Genetics and Psychic Framework integration will be
considered separately from the initial module restoration.

## Installation

1. Obtain a compatible module revision or release.
2. Place the module inside the RimWorld Mods directory.
3. Install the required dependencies.
4. Disable the original module or other replacements using
   the same package ID.
5. Enable this continuation in the appropriate load order.

The original package ID is retained:

`grimworld.talonOfTheEmperor`

Do not enable multiple versions of this module using the
same package ID simultaneously.

## Development Status

| Task | Status |
| --- | --- |
| Establish independent continuation | Complete |
| Establish staging branch | Complete |
| Investigate Shield Host armor painting | Complete |
| Restore missing Shield Host mask assets | Complete |
| Verify Shield Host armor fix | Complete |
| Full source and dependency audit | Pending |
| RimWorld 1.7 migration | Pending |
| Combat Extended compatibility audit | Pending |
| Module regression testing | Pending |
| Contributor and licensing review | Pending |
| Steam Workshop release | Planned |

## Development Workflow

| Branch | Purpose |
| --- | --- |
| main | Stable and tested releases |
| staging | Integration and pre-release testing |
| feature/* | Individual feature development |
| fix/* | Bug fixes |
| hotfix/* | Urgent stable-release fixes |
| experiment/* | Experimental functionality |

Changes are developed in dedicated branches and integrated
into staging before being considered for stable releases.

## Future Development

Potential future development includes:

- Additional Custodian Shield Host color palettes.
- Additional apparel patterns.
- Equipment and gameplay improvements.
- Optional Genetics Framework integration.
- Advanced Custodes biological mechanics.
- Optional Psychic Framework integration.
- Expanded Sisters of Silence and psychic suppression mechanics.

These features are not required for the initial restoration
and remain subject to technical feasibility.

## Project Documentation

Collection-wide documentation is maintained centrally in
the GrimWorld Framework repository.

- [Framework README](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Module List](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/MODULES.md)
- [Development Roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md)
- [Mod Compatibility List](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/COMPATIBILITY.md)
- [Module Changelog](CHANGELOG.md)

## Bug Reports and Contributions

Bug reports, compatibility reports, suggestions, localization,
artwork and code contributions are welcome.

When reporting an issue, please include the relevant RimWorld
version, module revision, modlist, reproduction steps and logs.

[Report a module issue](https://github.com/HarrowKrodarius/Talons-of-the-Emperor/issues)

## AI-Assisted Development

AI-assisted tools are used during development, including code analysis, troubleshooting, implementation assistance, documentation and testing.

All changes remain subject to maintainer review and appropriate validation. The maintainer remains responsible for development decisions and published releases.

AI assistance does not alter the ownership or attribution of original contributions.

## Credits

### Original Contributors

The original module credits the following contributors:

- Clashgore
- Tittymcswaggy
- Alite
- Abomination
- sk4p3g04t
- Sandwish

Credit for original source code, artwork, textures, gameplay
systems and other contributions remains with their respective
creators.

### Unofficial Continuation

**Harrow Krodarius**

Responsible for migration, maintenance, compatibility fixes
and future development of this unofficial continuation.

## Repository Links

- [Original Talons of the Emperor](https://github.com/GrimWorld-40-000/Talons-of-the-Emperor)
- [Unofficial Talons of the Emperor Continuation](https://github.com/HarrowKrodarius/Talons-of-the-Emperor)
- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Original GrimWorld Development Organization](https://github.com/GrimWorld-40-000)
- [Maintainer GitHub Profile](https://github.com/HarrowKrodarius)

## Licensing

Original content remains subject to its applicable licensing
and redistribution terms.

Original contributor attribution must be preserved.

Module-specific licensing and third-party redistribution
permissions will be reviewed before public release.

## Disclaimer

This is an unofficial, non-commercial community continuation.

It is not affiliated with, sponsored by or endorsed by the
original GrimWorld development team, Ludeon Studios or
Games Workshop.

Warhammer 40,000 and associated intellectual property belong
to their respective rights holders.

Future development and RimWorld version support are provided
on a best-effort basis.

---

**Preserve. Restore. Modernize. Expand.**

**Unofficially continued by Harrow Krodarius.**
