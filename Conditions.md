Conditions used by this mod share the same syntax as [Dynamic Armor Variants](https://www.nexusmods.com/skyrimspecialedition/mods/65963) which follows the same general behavior as game [Conditions](https://ck.uesp.net/wiki/Condition_Functions) do. To that end, linking conditions with AND and OR also follows the same principles as it does for those used by by Creation Kit. See the [Conditions](https://ck.uesp.net/wiki/Category:Conditions) for additional information.

# File Structure
Features which take a `Condition` parameter (such as Response and Topic Editing) can be given a list of conditions:
```yaml
conditions:
  - GetIsReference Player == 0 AND
  - IsInSameCurrentLocAsRef 0x198BA|Skyrim.esm LocTypeHold == 1 AND
```
Notice that:
* Each line represents a unique condition
* The function name is identical to the one stated on the [Wiki](https://ck.uesp.net/wiki/Condition_Functions)
* Arguments are separated by a single space character:
  * Function
  * Parameters (up to 2)
  * Comparison
  * Comparable
  * Connective
* To run a condition on a specific reference, use the following syntax:
  * `0x198BA|Skyrim.esm <> GetIsReference Player == 0 AND`
    * List the target reference first, then split it with <> and continue with the condition itself