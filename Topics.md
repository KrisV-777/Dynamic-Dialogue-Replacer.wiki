**Topics** are the core objects in dialogue—they typically represent the player's dialogue options and contain one or more associated **Topic Infos** (the actual NPC responses) which themselves may contain one or more new topics (response topics). DDR allows you to manipulate Topics in several ways:

* **Chance** the player's response text
* **Hide** one of the topic's response topics
* **Replace** one of the topic's response topics to another
* **Inject** additional response topics into the conversation

---

# File Structure

To edit Topics, add a `topics` section to your YAML configuration file:

```yaml
topics:
  - id: 0x267DE|Skyrim.esm
    affects: 0x267DC|Skyrim.esm
    replace: 0x123|Example.esp
    text: "This is the new player response"
    inject:
      - 0x123|Example.esp
      - 0xABC|OtherExample.esm
    conditions:
      - GetIsReference Player == 0 AND
    proceed: true
    check: false
    hide: false

  - id: ...
```

---

# Field Breakdown

## `id`

The Form ID of the (Root) **Topic** you want to edit, in the format `0xFORMID|PluginName`.  
*Default: `0`*

## `affects`

The Form ID of a **Response Topic** that this edit targets (i.e., the player response that will be hidden or replaced).  
> Example: Consider a simple Dialogue Tree:
> * (Topic 0) *You*: I want to enter this building.
>   * (Topic Info) *NPC*: Are you allowed to enter?
>     * (Topic 1) *You*: Yes
>     * (Topic 2) *You*: No  
>   * (Topic Info) *NPC*: I know you, you're not getting in.
>     * (Topic 3) *You*: I understand. Goodbye.
>     * (Topic 4) *You*: Then prepare to die.
>
> If you wish to hide or replace the "No" answer (ID 2), you need to list `2` in the `affects` field.  

*Default: `0`*

## `replace`

The Form ID of a new **Response Topic** to replace the `affects` Topic with.  
> Example: Assume we are given the dialogue tree above, and want to replace the "No" topic (ID 2) with the "I understand. Goodbye." one (ID 3).  
> To do this, we want to set `affects` to `2`, and the `replace` field to `3`. The resulting dialogue tree will be:
> * (Topic 0) *You*: I want to enter this building.
>   * (Topic Info) *NPC*: Are you allowed to enter?
>     * (Topic 1) *You*: Yes
>     * (Topic 3) *You*: I understand. Goodbye.
>   * (Topic Info) *NPC*: I know you, you're not getting in.
>     * (Topic 3) *You*: I understand. Goodbye.
>     * (Topic 4) *You*: Then prepare to die.  
>
> ⚠️ If the `id` field is left out, all occurrences of this topic will be edited, independent of its parent topic.  

*Default: `0`*

## `text`

The new player dialogue text.

> ⚠️ This is used when the topic appears as a player response. It's independent of `replace`, which affects outgoing responses from this topic.  

*Default: `""`*

## `inject`

A list of **Response Topic** Form IDs to inject, adding new dialogue options to the next NPC responses when this topic is selected.

> Injected response topics are added to *all* Topic Infos of this Topic, independent of the concrete NPC Response used.
> Example: Given the dialogue tree above, assume we wish to inject a new topic `(Topic 7) *You*: Trains are amazing.`
> Setting `inject` to `[7]` will now result in following dialogue tree:
> * (Topic 0) *You*: I want to enter this building.
>   * (Topic Info) *NPC*: Are you allowed to enter?
>     * (Topic 7) *You*: Trains are amazing.  
>     * (Topic 1) *You*: Yes
>     * (Topic 2) *You*: No  
>   * (Topic Info) *NPC*: I know you, you're not getting in.
>     * (Topic 7) *You*: Trains are amazing.  
>     * (Topic 3) *You*: I understand. Goodbye.
>     * (Topic 4) *You*: Then prepare to die.  
> 
> ⚠️ Injections only occur if there is at least one other valid topic available (regardless of whether it passes its own conditions).  

*Default: `[]`*

## `conditions`

A list of conditions (in Papyrus-like syntax) that must be met for this topic edit to apply.  
See the [Conditions Wiki Page](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Conditions) for more details.  
*Default: `[]`*

## `proceed`

Determines whether this edit "consumes" the topic, or allows other edits to be applied afterwards.  
*Default: `true`*


## `check`

If `true`, the edit only applies if there's at least one pre-existing valid player response in the original (unedited) topic.  
*Default: `false`*


## `hide`

If `true`, this hides the affected topic (removing it from available player choices).

> ⚠️ This option always consumes the editing process.  
> ⚠️ If the `id` field is left out, all occurrences of this topic will be edited, independent of its parent topic.  

*Default: `false`*


# Valid Configuration Requirements

A topic entry is considered **valid** if all of the following are true:

* If `text` exists, then `id` also needs to be present
* If `replace` is present, `affects` must also be provided (and both must refer to valid Topics)
* If `hide` is true, `affects` must also be provided (and refer to a Topic)
* If `inject` is specified, `id` needs to be present
* At least one of the following must be true:
  * `replace` is present
  * `text` is non-empty
  * `inject` is non-empty and contains valid Topics
  * `hide` is set to `true`

