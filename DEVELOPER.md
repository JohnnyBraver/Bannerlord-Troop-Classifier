# Using Troop Classifier 0.4.0 from a mod

Troop Classifier returns a tactical role from battle equipment. A consumer
might use it to populate a recruitment filter, preview a roster or assign a
spawned soldier to a formation. Enabling the dependency alone adds no UI or
formation orders. This release uses the `TroopRole` enum and works independently
of Bannerlord Data Library.

## Install and reference

Install the single-player module with `Modules/TroopClassifier/SubModule.xml`
and `Modules/TroopClassifier/bin/Win64_Shipping_Client/TroopClassifier.dll`.
Enable Native and SandBoxCore, then Troop Classifier, then the consumer.

For a source build, use the .NET SDK from the repository root. Set the path
to the installed game binaries.

```powershell
$gameRoot = Read-Host 'Bannerlord installation directory'
$gameBin = Join-Path $gameRoot 'bin/Win64_Shipping_Client'
dotnet build TroopClassifier/TroopClassifier.csproj -c Release "-p:BannerlordGameBin=$gameBin"
```

Copy `TroopClassifier/SubModule.xml` and
`TroopClassifier/bin/Release/TroopClassifier.dll` to the module paths above.
In your .NET Framework 4.7.2 mod project, define `BannerlordRoot` as the game
installation directory. Add this alongside your existing game references.
The installed dependency supplies the DLL at runtime.

```xml
<ItemGroup>
  <Reference Include="TroopClassifier">
    <HintPath>$(BannerlordRoot)\Modules\TroopClassifier\bin\Win64_Shipping_Client\TroopClassifier.dll</HintPath>
    <Private>false</Private>
  </Reference>
</ItemGroup>
```

Inside your module's `SubModule.xml` add this entry to `DependedModules`.

```xml
<DependedModule Id="TroopClassifier" DependentVersion="v0.4.0" Optional="false" />
```

## Choose the right question

Call the classifier on the game thread once equipment and item usages have
loaded. For agents, wait until spawn equipment is available.

```csharp
using System.Linq;
using TaleWorlds.Core;
using TaleWorlds.MountAndBlade;
using TroopClassifier;

public static class RoleQueries
{
    public static TroopRole RosterRole(BasicCharacterObject troop)
    {
        return TroopRoleClassifier.Classify(troop);
    }

    public static bool CanSpawnAsFootSlinger(BasicCharacterObject troop)
    {
        return TroopRoleClassifier.ClassifyAll(troop).Contains(TroopRole.Slinger);
    }

    public static TroopRole BattleRole(Agent agent)
    {
        return TroopRoleClassifier.Classify(agent);
    }
}
```

| Call | Equipment source | Mount decision | Result |
| --- | --- | --- | --- |
| `Classify(troop)` | All battle variants | Character's `IsMounted` for every variant | Most frequent role, with priority breaking ties |
| `ClassifyAll(troop)` | All battle variants | Horse slot of each kit | Distinct roles sorted by enum value |
| `Classify(agent)` | Agent's spawn weapons | Current `HasMount` | One role for that soldier at call time |

For example, take a foot troop with two shield-and-mace variants and one
sling variant. Its roster role is ShieldInfantry. Its possible roles include
Slinger. A soldier who rolls the sling returns Slinger even if the native
formation class is Infantry. A dismount can change the agent result, while
running out of stones leaves the spawn weapon unchanged.

The character overloads fall back to the character's equipment when no
battle variant is available. With no kit or a typed null character they
return LightInfantry or a singleton collection containing it. A typed null
agent also returns LightInfantry. Guard missing input separately when that
fallback could trigger a decision. `Classify(null)` is ambiguous in C#.

## Resolve competing equipment signals

The first matching row wins within each column. A shield carried by an
archer does not override the bow. The classifier examines alternate weapon
usages across the four primary slots.

| Order | On foot | Mounted |
| --- | --- | --- |
| 1 | Sling → Slinger | Sling → MountedSlinger |
| 2 | Bow → FootArcher | Crossbow → MountedCrossbowman |
| 3 | Crossbow → Crossbowman | Bow → HorseArcher |
| 4 | Pike → PikeInfantry | Other ranged weapon → MountedSkirmisher |
| 5 | Large swingable weapon → ShockInfantry | Couchable polearm → Lancer |
| 6 | Qualifying javelin kit → Skirmisher | Otherwise → MeleeCavalry |
| 7 | Shield and spear → SpearInfantry | |
| 8 | Shield → ShieldInfantry | |
| 9 | Otherwise → LightInfantry | |

- Two ordinary javelin stacks qualify. One qualifies when the kit lacks a
  shield or has at most three occupied weapon slots. A shield and one stack
  in a four-slot kit fail that test. Throwing knives, axes and pilum do not
  count as ordinary javelins. Mounted skirmishers use the broader ranged test.
- Pike detection checks polearm IDs and names for “pike”. Other polearms can
  satisfy the spear check except the thrown-polearm usage. Couching requires
  passive and mount-required usage flags.
- Shock detection includes two-handed swords, axes and maces, plus swingable
  two-handed weapons and swingable low-grip polearms. The thrown-polearm
  usage is excluded.

When variant counts tie, the character overload prefers the first tied role
in this list, from highest to lowest priority:

```text
MountedSlinger > MountedCrossbowman > HorseArcher > MountedSkirmisher >
Lancer > MeleeCavalry > Slinger > FootArcher > Crossbowman > PikeInfantry >
ShockInfantry > Skirmisher > SpearInfantry > ShieldInfantry > LightInfantry
```

Keep an explicit fallback for unfamiliar enum values in consuming code.
The position of a role in `ClassifyAll` tells you neither its frequency nor
its tie-break priority. For loadouts with mixed mount availability, the
representative result can even differ from all the per-kit results.

## Verify and troubleshoot

1. Call `Classify(agent)` for an initialized soldier in a test mission.
   Check `Documents/Mount and Blade II Bannerlord/Configs/TroopClassifier_Log.txt`
   for the troop ID, selected role, mounted state and weapon IDs.
2. Expect one diagnostic per troop ID, mounted state and weapon kit per
   mission. Character-only queries skip this log. The module resets the log
   on load, and logging errors are suppressed.
3. If a role surprises you, check which overload ran, inspect the weapon
   usages, then follow the rule order above. For a missing assembly, check
   the installed DLL, dependency ID and launcher order. Avoid shipping a
   second copy of the classifier DLL in the consuming module.

See the [implementation](TroopClassifier/TroopRoleClassifier.cs) for detection
details and [manifest](TroopClassifier/SubModule.xml) for the shipped version.
