Conditions allow you to control when edits (such as responses, topics, or scripts) apply. The syntax is shared with [Dynamic Armor Variants](https://www.nexusmods.com/skyrimspecialedition/mods/65963) and closely follows the behavior of game [Conditions](https://ck.uesp.net/wiki/Condition_Functions) in the Creation Kit. Similarly, logical operators such as `AND` and `OR`, behave the same as they do in the Creation Kit. (See [Condition Functions (CK Wiki)](https://ck.uesp.net/wiki/Condition_Functions))

---

## File Structure

Any editing block that supports `conditions` (e.g., Topic Infos, Topics, Scripts) can define a list like this:

```yaml
conditions:
  - GetIsReference Player == 0 AND
  - IsInSameCurrentLocAsRef 0x198BA|Skyrim.esm LocTypeHold == 1 AND
```

---

## Syntax Overview

Each condition line follows this format:

```
[FormID <>] Function Arg1 [Arg2] Comparison Value [LogicalOp]
```

### Example

```yaml
conditions:
  - 0x198BA|Skyrim.esm <> GetIsReference Player == 0 AND
```

This means: *Run `GetIsReference Player == 0 AND` on the object `0x198BA|Skyrim.esm`*.

---

### Condition Fields

| Part            | Description                                                                    |                                                                                           
| --------------- | ------------------------------------------------------------------------------ |
| **Target Form** | Optional, if the condition applies to a specific form (like the speaker or target). Given as `0xFormID\|PluginName` |                                         
| **Function**    | The CK function to use (e.g. `GetIsReference`, `IsInFaction`, `GetDead`, etc.) |                                                                                           
| **Arg1, Arg2**  | Function arguments, typically FormIDs or numeric values.                       |                                                                                           
| **Comparison**  | `==`, `!=`, `>`, `>=`, `<`, `<=`                                               |                                                                                           
| **Value**       | The value to compare the function result against.                              |                                                                                           
| **LogicalOp**   | `AND` or `OR`, used to chain multiple conditions.                              |                                                                                           

---

## Reference Mapping

To simplify your YAML files, you can define named references using `refMap`. These can be reused across your conditions:

```yaml
refMap:
  reference1: 0x123456|Plugin1
  reference2: 0xABCDEF|Plugin2
```

Then, use them in your conditions:

```yaml
conditions:
  - IsInSameCurrentLocAsRef reference1 reference2 == 1 AND
```

> Note: Reference names are **case-insensitive**, so `reference1`, `Reference1`, and `REFERENCE1` all refer to the same form.

---

## Notes

* Each condition must be written on a separate line.
* Arguments are separated by a **single space**.
* Conditions without a specific form will run on the default context (usually the speaker).
* Complex logical expressions should be split across multiple lines and will be evaluated in order.

