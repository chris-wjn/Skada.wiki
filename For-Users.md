# Elements

There are 6 elements included in Skada— Heat, Cold, Lightning, Ender, Wither, and Aether. Non-elemental damage is called ”Basic” damage, which is considered a 7th element behind the scenes, but isn’t considered as such thematically.

Elemental damage can primarily be found on weapons. The tooltip for a weapon shows its total damage, and underneath that is the weapon’s elemental split. The elemental split of a weapon refers to how its damage is split among each element.

Each element has three corresponding attributes: Base Damage, Affinity, and Resistance. Base damage is a flat number which is applied on any attack regardless of weapon (including unarmed). Affinity is a multiplier  applied to the total amount of damage done by that element. The order of operations for this is shown in the math page.

Resistance is the defensive attribute for each element and is applied to every living entity. It works on a very simple, linear system, where 1 resistance = 10% damage reduction to that element. So, 10 resistance means complete immunity to an element. This number can be negative, so -1 resistance would mean 10% extra damage from that element, and -100 would mean 1000% extra damage from that element.

# Attack Types

Attack types are the ”modes” a weapon can switch between which influence their stats to a great degree. There are 3 attack types in Skada— Strike, Thrust, and Slash. A weapon can have 1, 2, or all 3 attack types.

First and foremost, each attack type has a resistance attribute that functions in the same way as elemental resistance. Attack type resistances are more powerful than elemental resistances because they apply to the total damage of an attack instead of just 1 element.

Meet a mob with high thrust resistance? You may want to switch your sword to slashing mode.

Attack types determine following stats of a weapon:

* Min/Max Reach: The target must be in this ”sweet spot” range for the attack to hit. Too close, and the attack will deal a fraction of its proper damage. Too far, and the attack will miss entirely.

* Attack Speed: self-explanatory.

* Lethality: A stat that represents the cutting power, thrusting power, striking power of a weapon, factoring things like blade weight, flexibity, hardnees, shape, and more. Lethality affects each attack type differently. For slash, lethality gives a damage bonus. For thrust, lethality gives % current hp damage. For strike, lethality gives % armour penetration. The effects of lethality are mitigated by the target’s armour toughness.

* Aim(melee): A percentage stat that determines how clean of a hit an attack was. Any attack made deals 50-100% of expected damage. The higher the attack’s aim, the higher the chance to do a greater % of expected damage. At 100% aim, the attack will always do full damage.

* Aim(ranged): A percentage stat that affects projectile deviation from the crosshair. 75% is vanilla bow accuracy, and 100% means the projectile will go exactly where the crosshair is pointed every time.

* Damage Bonus(melee): A bonus to attack damage for an attack. This is usually not used, but can be set in configs to help balance weapons.

* Velocity(ranged): The velocity of the ranged weapon. Since projectiles deal damage according to speed, the damage bonus field in the json entry for ranged weapons are converted to velocity bonus.

WIP
