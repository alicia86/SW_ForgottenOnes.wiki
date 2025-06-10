# RPG Sage: Player Quick Start

This page contains a brief summary of the most common RPG Sage commands you will use as a player in this campaign. This is not a comprehensive guide.

For a full list of all commands, features, and advanced usage, the **[Official RPG Sage Wiki](https://github.com/SupeLegacy/rpg_sage/wiki)** should be considered the definitive source of information.

---

### Posting In-Character (Dialog)

To post a message as your character, simply start your message with `pc::`. The bot will then delete your original message and repost it under your character's name and avatar.
> ```
> pc:: Varda sips her tea and looks at the newcomer. "Well now, what have we here?"
> ```

#### Editing & Deleting Posts
* **To Edit:** ***Reply*** directly to the message you want to change and start your new message with `edit::`.
    > ```
    > edit::Varda sips her tea and looks at the newcomer suspiciously.
    > ```

     * You can alter additional parts of your original message, such as display name or color by including them in your reply as you would a normal Dialog command.

     Examples:

     > ```
     > edit::#ff00ff::updated content
     > edit::https://img.rpgsage.io/253330271678627841/characters/mal/mal.png::updated content
     > ```

![image](https://github.com/user-attachments/assets/8ef1c0fb-8bb5-4642-93a3-bbdeacdcf9c0)

* **To Delete:** React to the message you want to remove with the ❌ emoji. Players can only delete their messages, while a GM can delete any message.

#### Auto Dialog
If you are posting in-character for an extended period, you can have the bot automatically proxy your messages without the `pc::` prefix.
* **Turn On Auto Dialog:** (You can also specify a channel)
> ```
> sage! pc auto on
> sage! pc auto on #ch2_coming-storm
> ```

* **Turn Off Auto Dialog:** 
> ```
> sage! pc auto off`
> ```

---

### Rolling Dice

To make a dice roll, type the standard dice notation inside square brackets `[ ]`.
Find the full list of dice commands detailed [here](https://github.com/rpg-sage-creative/rpg-sage/wiki/Dice).

#### Simple Rolls
> ```
> [1d20]
> [3d6]
> ```

#### Rolls w/ Modifiers
> ```
> [1d20+7]
> [2d8+3]
> ```

#### Rolls w/ Descriptions
You can add text after the roll formula to describe the purpose of the roll.
> ```
> [1d20+9 to hit with blaster]
> [3d8+4 blaster damage]
> ```


#### Secret Rolls
> **Note:** Including the word "secret" in your roll description will flag it for RPG Sage. Depending on the channel rules, this may be sent as a private roll to the GM's channel instead of being shown to everyone.
> ```
> [1d20+5 secret stealth check]
> ```

---

### Managing Your Character

#### Viewing Your Details
To see a summary of the character sheet you imported into the bot, including your stats, color, and Auto Dialog channels, use the following command:
> ```
> sage!pc details
> sage!pc status
> ```

#### Updating Your Character
You can update parts of your character profile, like your display alias or color, directly in Discord without needing to re-import your sheet. Character Options are detailed [here](https://github.com/rpg-sage-creative/rpg-sage/wiki/Character-Options).
> ```
> sage!pc update alias="Scoundrel"
> sage!pc update color="#01AB99"
> ```