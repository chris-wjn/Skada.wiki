# Damage Calculation
![1b8cb6f2c24ea923bf76dabf3e76e260](https://i.gyazo.com/8e2ea0ac61d9fc25a038e0f690500425.png)

## Accuracy Calculation
![11bf55b62031444257d2168b13483182](https://github.com/user-attachments/assets/025ec4d9-b454-43a2-bf72-32f175d668e4)

This is essentially just a bell curve, with the peak being full damage. The further you get away from the peak in either direction, the less damage is dealt. Higher accuracy makes the bell curve narrower, while low accuracy flattens it.

## Lethality Calculation
![dae6769abe836f8a4c925ecb62f227a6](https://github.com/user-attachments/assets/caa6812f-c01a-43dc-8141-e68bed8a2da3)

Below each formula is just a notable breakpoint

## Attack Type Resistance
One point of attack type resistance is worth 10% damage reduction to that attack type, additively (1 = 10%, 2 = 20%, 3 = 30%, etc). This is applied to the total damage.

## Armour to Damage Reduction formula
![708343ef2e90ac1f18e15c17a6d851c8](https://github.com/user-attachments/assets/ba9b33b6-2087-4609-a8b2-76a9dc33c0f7)

Once armour is converted to damage reduction, the attack damage is reduced by that percentage.

## Element Calculation (per element)

damage = (base damage + attack split) $\times$ (1 + affinity) $\times$ (1 - (resistance $\times$ 0.1))

# Auto-Generation Calculations (subject to change)
![434302d57e5bf3e9a2d1f5fd02dab742](https://github.com/user-attachments/assets/10cda1cb-601a-4069-8539-f89e0f0e55df)

![4988673e4f0e2e01b10617a0ba0dfc03](https://github.com/user-attachments/assets/7acb61fd-beda-4541-a494-73bbe143a322)

![6a11eb6b70647130a0989e6ae80c0c68](https://github.com/user-attachments/assets/8abfffff-87d9-42b1-bd6d-da573d444fba)

