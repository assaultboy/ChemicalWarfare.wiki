# Users
There are two types of delivery methods for chemicals. Projectiles and static explosives.

Static explosives are things such as IEDs. They are similar to the standard variants, however they are labeled as having a chemical payload.

The same holds true for projectiles such as mortar shells.

Note both these types support vanilla and ACE.

***

# Mission Makers / Mod Makers
Chemical ammo is defined in cfgAmmo. The following values are used to customize the ammo:
* CBRN_isPlacedExplosive : When set to 1, the system will treat this as a placed explosive such as an IED
* CBRN_isProjectile : When set to 1, the system will treat this as a projectile such as a mortar
* CBRN_chemicalType : This defines the type of chemical the ammo delivers
* CBRN_heightOfBurst : When the ammo is a projectile, this defines the height of air burst. For explosives this defines the height of the created cloud
* CBRN_sprayWidth : This defines the radius of the created cloud
* CBRN_lifetime : This defines the lifetime of the create cloud

When spawning a projectile through scripts, use `CBRN_fnc_handleProjectile` to ensure it is handled properly by the mod. For projectiles fired normally, it is called automatically.  
Note this function must be called where the projectile is local.
```sqf
private _projectile = "Sh_82mm_AMOS_Chem_Type0" createVehicle ([0,0,200] vectorAdd getPos player);
_projectile setVelocity [0,0,-10];
_projectile call CBRN_fnc_handleProjectile;
```