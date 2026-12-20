# Changelog

All notable changes to the GrimWorld 40,000 Talons of the Emperor
Unofficial Continuation will be documented here.

## Unreleased

### RimWorld 1.7 Migration (GW-009)

- Declared the Vanilla Expanded Framework dependency and pointed
  the Framework and Core dependencies at the maintained
  repositories; module version 1.0.0; removed the original
  Workshop publication identifier.
- Sorted the 1.7 definitions by definition type.
- Moved shared textures to Common/Textures and the vehicles to
  1.7/Mods/Vehicles with their textures in Common/Mods/Vehicles,
  loaded only with Vehicle Framework.
- Added UTF-8/LF text rules and a standard .gitignore.

### Vehicles

- Added own vehicle sound definitions; the vehicles no longer use
  sound definitions from Angels of Death or Hammer of the Imperium.
- Added Combat Extended vehicle patches, one per vehicle. Combat
  Extended removes the GrimWorld non-CE vehicle ammunition and had
  no Talons vehicle patch, so the turrets could not be reloaded.
- Combat Extended: the las turrets now hit pawns and vehicles
  (projectile speed and shot height set).
- Combat Extended: fixed every second shot of the twin-barrelled
  Caladius turrets hitting the ground in front of the tank.
- Caladius: the main gun is now the twin iliastus accelerator
  cannon (burst and rapid-fire modes) instead of a 400-damage
  laser; the front gun is the twin lastrum bolt cannon.
- Caladius: added upgrades for a twin arachnus heavy blaze cannon
  and twin neutronium cascade projectors (placeholder art).
- Vehicle descriptions list crew, armament, ammunition and fuel,
  with ammunition links; corrected the Caladius crew and the
  blueprint fuel type.

### Fixed

- Restored missing body-independent Custodian Shield Host armor
  mask textures for south, north and east directions.
- Reused the corresponding original Male mask textures without
  modifying the original artwork.

### Changed

- Updated unofficial continuation metadata.
- Preserved the original package ID.
- Preserved original contributor attribution.

### Documentation

- Added module README.
- Added module-specific changelog.
- Linked centralized GrimWorld development documentation.
- Added NOTICE, LICENSE, ROADMAP and BUILDING.

### Testing

- Confirmed that the directional armor textures are identical
  to their Male body-type equivalents.
- Confirmed that the restored mask files are required by the
  existing apparel texture resolution rules.
- In-game verification passed. Armor painting works correctly, with no missing texture errors detected.
- Startup acceptance: original run 97885fc9 (38/0) and final
  migrated run 47319d89 (42/0), both with no error markers.
- Gameplay and save/reload checklists passed in a full mod list
  with Combat Extended and Vehicle Framework.

### Development

- Established the module staging branch.
