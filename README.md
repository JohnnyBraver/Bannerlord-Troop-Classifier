# Bannerlord Troop Classifier

Bannerlord Troop Classifier is a lightweight shared dependency for mods that need
consistent tactical troop roles. It classifies real battle equipment rather than
troop-tree labels, so a troop's rolled loadout determines its battlefield role.

It currently provides Light Infantry, Shield Infantry, Shock Infantry,
Skirmisher, Pike Infantry, Spear Infantry, Slinger, Foot Archer, Crossbowman,
Melee Cavalry, Lancer, Mounted Skirmisher, Mounted Crossbowman, Mounted Slinger,
and Horse Archer roles. Foot and mounted slingers are distinct from bow
archers. Only ordinary javelins count for foot skirmisher classification;
throwing knives, axes, and Pilum do not.

The module has no settings and does not change gameplay by itself. Consumer mods
own their UI, saved configuration, and behaviour; Troop Classifier owns only the
shared role contract and equipment rules.

## Installation

Install this module alongside any mod that declares it as a requirement, then
enable it before those mods in the Bannerlord launcher.
