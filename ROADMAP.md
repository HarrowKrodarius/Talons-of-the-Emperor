# Talons of the Emperor Development Roadmap

The collection-wide development plan is maintained in
[GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md).

The authoritative live task tracker is the
[GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2).

## Phase 01 - Restoration (complete)

Task: GW-009.

Completed within the documented technical scope:

- Restoration of the missing Custodian Shield Host armour masks.
- Original runtime baseline investigation.
- Dependency and metadata standardization, including the
  previously missing Vanilla Expanded Framework dependency.
- 1.7 definitions sorted by definition type.
- Shared texture loading through Common.
- Vehicle Framework content moved to the collection layout
  (Mods/Vehicles), loaded only with Vehicle Framework.
- Vehicle turret and engine sounds no longer depend on
  definitions from Angels of Death or Hammer of the Imperium.
- Combat Extended vehicle patches, one per vehicle, including
  the las turret aiming and twin-barrel fixes.
- Lore-accurate Caladius armament (twin iliastus accelerator
  cannon) with arachnus heavy blaze cannon and neutronium
  cascade upgrades.
- Vehicle description stat blocks with ammunition links.
- Text and ignore rules.
- Native independent module version metadata.
- Automated startup runtime acceptance.
- Gameplay and save/reload testing in a full mod list.

## Compatibility Notes

The collection-wide compatibility checks before the release are
complete, with documented limitations; see
[README.md](README.md) and the central roadmap. Topics noted
during the restoration of Talons of the Emperor:

- Gameplay without Combat Extended.
- Gameplay without Vehicle Framework and Save Our Ship 2.
- Research order without Angels of Death.
- Combat Extended melee values for the Executioner Greatblade
  (planned Combat Extended compatibility task).
- Combat Extended vehicle patches for the other modules' turrets
  (GW-053).
- Other applicable official DLC functionality.

## Phase 02 - Initial Workshop Release (complete)

Version 1.0.0 was released on 2026-12-22:
[Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3860696254),
part of the [GrimWorld Unofficial collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3860700249).

The original Workshop publication identifier must not be reused.

## Post-Release Development

Potential future work includes:

- A Custodes starting scenario ([GW-060](https://github.com/HarrowKrodarius/Talons-of-the-Emperor/issues/2)).
- Removing the identical copy of the Core Imperialis Backpack
  apparel layer.
- Reviewing unused trader stock tags.
- Own art for the Caladius upgrade turrets (placeholder art
  for now).
- Collection-wide vehicle weapon balance, including the
  lascannon damage defect shared with Hammer of the Imperium
  and Angels of Death.
- Further compatibility improvements.

The order of new work across the collection is in the
[central roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md#current-order-of-work).

All future development remains subject to the central roadmap,
technical feasibility and applicable permissions.
