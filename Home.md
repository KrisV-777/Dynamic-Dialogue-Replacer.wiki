
# Dynamic Dialogue Replacer (DDR)

**Dynamic Dialogue Replacer (DDR)** is a modding framework that enables runtime manipulation and editing of in-game dialogue using simple `.yaml` configuration files—**no plugin required**.

DDR is split into three major feature categories, each with its own purpose and functionality:

* **[Topic Infos](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Response-Replacement)**: Replace or modify existing NPC dialogue lines and voice assets.
* **[Topics](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Topic-Editing)**: Hide, replace, or inject new dialogue topics that players can use during conversations.
* **[Text Replacement (Script)](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Scripting)**: Use Lua scripts to dynamically change dialogue text during gameplay.

Each section is explained in detail on its dedicated page. If you're new to DDR, continue reading to learn about the universal file structure used across all feature types.

---

## File Structure

All DDR configuration files are written in **YAML** and must follow a specific structure. Regardless of which feature you're using, every file must begin with a `Version` field, which determines how DDR parses the rest of the file:

```yaml
Version: 1
```

Make sure this version number matches the documentation you're following—this wiki assumes you're using `Version: 1`.

To get started, create a new `.yml` file inside the following folder:

```
Data/SKSE/DynamicDialogueReplacer/
```

You can name your file anything you like. The minimal required structure looks like this:

```yaml
Version: 1
# Add your configuration here
```

Be sure to check the `DynamicDialogueReplacer.log` file in your SKSE log directory to verify that your file is being loaded correctly.

---

## Next Steps

Depending on what you want to achieve, continue to one of the following sections:

* **[Topic Infos](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Response-Replacement)** — Modify or replace existing dialogue lines and voice files.
* **[Topics](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Topic-Editing)** — Add, hide, or override dialogue topics used in conversations.
* **[Text Replacement (Script)](https://github.com/Scrabx3/Dynamic-Dialogue-Replacer/wiki/Scripting)** — Use Lua scripts to dynamically alter dialogue text at runtime.

---
