**Topic Infos** refer to individual spoken lines from NPCs—whether as responses to player dialogue, lines in scenes, combat barks, or other voiced interactions. In essence, any time an NPC says something aloud, a Topic Info is being used.

This page explains how to use DDR to dynamically edit these Topic Infos at runtime.

---

# File Structure

To edit Topic Infos, add a `topicInfos` sequence node to your YAML configuration file. Each item in this list defines a Topic Info you wish to modify:

```yaml
topicInfos:
  - id: 0x2ABB7|Skyrim.esm
    responses:
      - keep: true  # Do not apply any edits to the first response text
      - keep: false
        subtitle: "This is your new Subtitle Line for the second response in this Topic Info"
        path: path/to/voice/file
    conditions:
      - GetIsReference Player == 0 AND
    voices:
      - 0x3924E|Skyrim.esm
      - 0xABCDEF|SomeMod.esp
    random: false
    cut: false

  - id: ...
```

---

# Field Breakdown

## `id`

The Form ID of the Topic Info you want to edit, written in the format `0xFORMID|PluginName`.  
**Required**

## `responses`

A list of replacement entries for each NPC response line (at least 1). These are applied in order—i.e., the first object edits the first original response, the second edits the second, and so on.

Each response object can include:

* **`keep`**: Whether to preserve the original response. If `true`, no changes are made to this entry.
  *Default: `false`*

* **`subtitle`**: The new subtitle text that will fully replace the original line.
  *Default: `""`*

* **`path`**: Path to the voice line file (a `.fuz` file). This can be:

  * A direct path:
    `my/path/file.fuz`
  * A variable path using special keys (must start with `$`):
    `$my/path/[VOICE_TYPE]/file.fuz`

    **Variable path keys:**
    * `[VOICE_TYPE]`: Editor ID of the voice type, e.g., `MaleUniqueSheogorath`
    * `[VOICE_MOD_FILE]`: Plugin that last edited this voice type, e.g. `NewMerchantVoices.esp`

  *Default: `""`*

**Required**

## `conditions`

A list of conditions (in Papyrus-like syntax) that must be met for the replacement to apply.  
See the [Conditions Wiki Page](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Conditions) for more details.  
*Default: `[]`*

## `voices`

Shorthand for applying a [GetIsVoiceType](https://ck.uesp.net/wiki/GetIsVoiceType) condition. List the Form IDs of allowed voice types here.  
*Default: `[]`*

## `random`

If `true` and there is more than 1 (valid) replacement available for this topic, randomly select one of them.  
If `false` this response will be selected immediately and consume the replacement.
> ⚠️ If there are 2 or more (valid) responses which have this field set to `false`, the response winning the conflict is unspecified.   

*Default: `false`*

## `cut`

If the number of replacement responses is fewer than the original Topic Info has, setting this to `true` removes the extra original responses.  
If `false`, the unmatched responses are kept unchanged.  
> **Example**: Replacing a topic info with 4 responses, but only listing 3 responses in the `responses` field:
>  * If `true`, the fourth will be removed from the Topic Info.
>  * If `false`, the fourth response will be kept unchanged (as if there was a fourth item in your `responses` section with `keep = true`)

*Default: `true`*

