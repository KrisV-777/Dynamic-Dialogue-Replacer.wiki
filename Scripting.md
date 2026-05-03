**Scripting** allows for dynamic and fine-tuned editing of any dialogue string shown in-game. Scripts are written in **Lua** and executed at runtime for each line of dialogue, enabling context-sensitive and state-aware text manipulation.

---

# File Structure

To use scripting in your configuration, add a `scripts` section to your YAML file:

```yaml
scripts:
  - script: myScript.lua
    speaker: 0x198BA|Skyrim.esm
    target: 0x14|Skyrim.esm
    type: 0

  - script: ...
```

---

# Field Breakdown

## `script`

The name of the Lua script file to execute.
* Relative to `Data/SKSE/DynamicDialogueReplacer/Scripts/`.  

**Required**

## `type`

Specifies when the script should run, based on the dialogue type:

* `0` – Run on **any** dialogue line (default)
* `1` – Run **only** for player dialogue (Topics)
* `2` – Run **only** for NPC dialogue (Topic Info responses)

## `speaker`

Only run the script if this Form ID is the **speaker** (or the person being talked to).  
*Default: `0`* (always applies)

## `target`

Only run the script if this Form ID is the **target** (the person being spoken to).  
*Default: `0`* (always applies)


---

# Lua Scripts

Lua scripts must define a function called `replace(text)` which receives the current dialogue string and returns the edited version:

```lua
function replace(text)
  -- modify the text as needed
  return text
end
```

## Stateful Scripts

Lua environments are **preserved between executions**, meaning you can store state across calls:

```lua
counter = 0

function replace(text)
  counter = counter + 1
  return tostring(counter)
end
```

This example replaces dialogue with an incrementing number on each execution.

---

## Standard Library Support

Scripts have access to the following Lua standard library components:

* Basic Functions
* String Functions
* Table Functions
* Math Functions
* Package/Module Functions

For reference: [Lua 5.1 Manual](https://www.lua.org/manual/5.1/)

---

## DDR-Provided API

In addition to Lua’s standard library, DDR provides extra **functions and properties** to interact with the Skyrim runtime.

### Functions

| Function                                        | Description |
| ----------------------------------------------- | ------------------------------------------------------------------------ |
| `get_formid(formid, modname)`                   | Returns full Form ID of an object, or `0` if invalid args                |
| `has_keyword(formid, keyword_name)`             | Returns `1` if form has keyword, `0` if not, `-1` if invalid args        |
| `is_in_faction(formid, faction_formid)`         | Returns `1` if in faction, `0` if not, `-1` if invalid args              |
| `get_faction_rank(formid, faction_formid)`      | Returns the faction rank of this actor, `-1` if invalid args             |
| `has_magic_effect(formid, mgeff_formid)`        | Returns `1` if magic effect is present, `0` if not, `-1` if invalid args |
| `get_relationship_rank(formid1, formid2)`       | Returns one of: `kLover`, `kAlly`, `kConfidant`, `kFriend`, `kAcquaintance`, `kRival`, `kFoe`, `kEnemy`, `kArchnemesis`, `""` |
| `get_sex(formid)`                               | Returns `0` = male, `1` = female, `-1` = invalid                         |
| `get_name(formid)`                              | Returns the name of the object, or `""` if unnamed/invalid               |
| `read_text_file(path)`                              | Read and return the contents of a text file. Path relative to `Data\\SKSE\\DynamicDialogueReplacer`. Returns `""` is the path is invalid.              |
| `read_json_file(path)`                              | Parse a json file and return its contents as a lua object. Path relative to `Data\\SKSE\\DynamicDialogueReplacer`. Returns `nil` if the path is invalid.             |
| `send_mod_event(event, strArg, numArg, formid)` | Sends a mod event to Papyrus (receive using `RegisterForModEvent`)       |
| `log_info(message)`                             | Writes an info message to `DynamicDialogueReplacer.log`                  |
| `log_error(message)`                            | Writes an error message to `DynamicDialogueReplacer.log`                 |

---

### Properties

| Property     | Description                                                           |
| ------------ | --------------------------------------------------------------------- |
| `context`    | `1` for player dialogue (Topics), `2` for NPC responses (Topic Infos) |
| `speaker_id` | Form ID of the speaking actor                                         |
| `target_id`  | Form ID of the actor being spoken to                                  |

