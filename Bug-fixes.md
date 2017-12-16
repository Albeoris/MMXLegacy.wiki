# Windsword: Perfect Strike fix
> When the Windsword performs a melee attack against an enemy with full Health, the first strike cannot be blocked or evaded and is always a critical.

The first-strike test uses the current and maximum health of the character to compare. But when comparing, the coefficient of increasing the life of enemies was not uses. Because of this, the current health of the enemy was almost always more or less than the "maximum". Now the mechanics correspond to the description.