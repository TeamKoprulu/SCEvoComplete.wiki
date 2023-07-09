Nearly every major entity has been scoped into Data Collections, for easier organization and duplication. Major entities are split into the following:

* Units
* Weapons
* Abilities
* Researches

For ID definition, the larger scope is always the holding unit. IDs are defined as follows:

Units have their Broodwar name suffixed with SCBW as their ID. Examples are:

* Marine - MarineSCBW
* Dark Templar - DarkTemplarSCBW

Weapons have their owning unit id, with Weapon appended. If the unit has more than one weapon, the suffix for the target plane is added. Examples are:

* Gauss Rifle (Marine) - MarineSCBWWeapon
* Gauss Rifle (Raynor) - JimRaynorSCBWWeapon
* Photon Blasters (Scout) - ScoutSCBWWeaponGround
* Anti-Matter Missiles (Scout) - ScoutSCBWWeaponAir

Abilities have their owning unit id, with the abil name appended. Abilities that are a a very intrinsic part of the unit are instead scoped as part of the governing unit collection. Examples are:

* Maelstrom - DarkArchonSCBWMaelstrom
* Stimpack (Marine) - MarineSCBWStimpack
* Stimpack (Firebat) - FirebatSCBWStimpack
* Transport (Dropship) - DropshipSCBW@Transport
* Lurker Aspect (Hydralisk) - LurkerSCBW@Morph

Researches and upgrades will have their general role, and if it affects a single unit, its unit id prefixed. Examples are:

* Leg Enhancements (Zealot) - ZealotSCBWSpeedUpgrade
* Research Mind Control (Dark Archon) - DarkArchonSCBWMindControlResearch