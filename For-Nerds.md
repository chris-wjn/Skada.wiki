# Damage Calculation
![1b8cb6f2c24ea923bf76dabf3e76e260](https://github.com/user-attachments/assets/62b71c2c-bdcb-42c4-ba8f-b25bb33746ca)

## Accuracy Calculation
![11bf55b62031444257d2168b13483182](https://github.com/user-attachments/assets/025ec4d9-b454-43a2-bf72-32f175d668e4)

This is essentially just a bell curve, with the peak being full damage. The further you get away from the peak in either direction, the less damage is dealt. Higher accuracy makes the bell curve narrower, while low accuracy flattens it.

## Attack Type Resistance
One point of attack type resistance is worth 10% damage reduction to that attack type, additively (1 = 10%, 2 = 20%, 3 = 30%, etc). This is applied to the total damage.

## Armour to Damage Reduction formula
![708343ef2e90ac1f18e15c17a6d851c8](https://github.com/user-attachments/assets/ba9b33b6-2087-4609-a8b2-76a9dc33c0f7)

Once armour is converted to damage reduction, the attack damage is reduced by that percentage.

## Element Calculation (per element)

damage = (base damage + attack split) $\times$ (1 + affinity) $\times$ (1 - (resistance $\times$ 0.1))