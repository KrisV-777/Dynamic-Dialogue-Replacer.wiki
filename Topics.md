**Topics** are the core objects in dialogue—they typically represent the player’s dialogue options and contain one or more associated **Topic Infos** (the actual NPC responses) which themselves may contain one or more new topics (response topics). DDR allows you to manipulate Topics in several ways:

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
```

---

# Field Breakdown

## `id`

The Form ID of the **Topic** you want to edit, in the format `0xFORMID|PluginName`.
**Required**

## `affects`

The Form ID of a **Topic Info** that this edit targets (i.e., the response that will be hidden or replaced).
*Default: `0`*

## `replace`

The Form ID of a new **Topic Info** to replace the `affects` Topic Info with.
*Default: `0`*

## `text`

The new player dialogue text.

> ⚠️ This is used when the topic appears as a player response. It's independent of `replace`, which affects outgoing responses from this topic.
> *Default: `""`*

## `inject`

A list of **Topic Info** Form IDs to inject as additional NPC responses when this topic is selected.

* Injected lines are added in addition to existing ones.
* Injections only occur if there is at least one other valid topic available (regardless of whether it passes its own conditions).
  *Default: `[]`*

## `conditions`

Conditions that must pass for this topic edit to apply.
*Default: `[]`*
Refer to the [[Conditions Wiki Page](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Conditions)](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Conditions) for syntax and examples.

## `proceed`

Determines whether this edit "consumes" the topic, or allows other edits to be applied afterwards.
*Default: `true`*


## `check`

If `true`, the edit only applies if there's at least one pre-existing valid player response in the original topic.
*Default: `false`*


## `hide`

If `true`, this hides the affected topic (removing it from available player choices).

* If `affects` is omitted, *all* topics from this branch are hidden—except those previously injected.
* This option always consumes the editing process.
  *Default: `false`*


## Valid Configuration Requirements

A topic entry is considered **valid** if all of the following are true:

* `id` is provided and refers to a valid **Topic**
* If `replace` is used, `affects` must also be provided (and both must refer to valid Topics)
* At least one of the following must be true:

  * `replace` is present
  * `text` is non-empty
  * `inject` is non-empty and contains valid Topic Infos
  * `hide` is set to `true`

