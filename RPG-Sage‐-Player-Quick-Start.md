# RPG Sage: Player Quick Start

This page contains a brief summary of the most common RPG Sage commands you will use as a player in this campaign. This is not a comprehensive guide.

For a full list of all commands, features, and advanced usage, the **[Official RPG Sage Wiki](https://github.com/SupeLegacy/rpg_sage/wiki)** should be considered the definitive source of information.

---

## Posting In-Character (Dialog)

To post a message as your character, simply start your message with `pc::`. The bot will then delete your original message and repost it under your character's name and avatar.
> ```
> pc:: Varda sips her tea and looks at the newcomer. "Well now, what have we here?"
> ```

### Editing & Deleting Posts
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

### Auto Dialog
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

## Rolling Dice

To make a dice roll, type the standard dice notation inside square brackets `[ ]`.
Find the full list of dice commands detailed [here](https://github.com/rpg-sage-creative/rpg-sage/wiki/Dice).

#### Simple Rolls
> ```
> [1d20]
> [3d6]
> ```

### Rolls w/ Modifiers
> ```
> [1d20+7]
> [2d8+3]
> ```

### Rolls w/ Descriptions
You can add text after the roll formula to describe the purpose of the roll.
> ```
> [1d20+9 to hit with blaster]
> [3d8+4 blaster damage]
> ```


### Secret Rolls
> **Note:** Including the word "secret" in your roll description will flag it for RPG Sage. Depending on the channel rules, this may be sent as a private roll to the GM's channel instead of being shown to everyone.
> ```
> [1d20+5 secret stealth check]
> ```

## Using Macros for Quick Rolls

To speed up gameplay, especially in combat, we have a number of pre-built macros available on the server. A macro is simply a shortcut that tells the bot to roll a complex series of dice with a single, simple command. See the [RPG Sage Wiki](https://github.com/rpg-sage-creative/rpg-sage/wiki/Dice-Macro) for a full explanation on creating and using Macros

### Listing All Macros

To see a full list of all macros currently available on the server, you can use the following command in the bot channel:
> ```
> sage! macro list
> ```

[Here is the list](https://docs.google.com/spreadsheets/d/e/2PACX-1vQnEg5o0rLw1_O6zXA4QNUeQvt4A0uvVXPMtEhwAX4h9pUbbHAXXEHkYKkmeVstit7Z15An1RYQGbRX/pubhtml?gid=1566290861&single=true) of Macros that have been set up under the `Server` list under categories `SWSE-Skill` and `SWSE-Attack`

---
### How to Use Macros

Macros are invoked using the same square bracket `[ ]` notation as regular dice rolls. Some macros are simple, while others can take "arguments" to modify the roll.

#### Skill Check Macros

There is a macro for every skill in the game. To use one, simply type the skill's name in brackets. You can also add an optional bonus for any circumstantial modifiers.

> **Examples:**
> ```
> [Perception]
> [Stealth b=5]
> [UseTheForce b=2]
> ```

The macro will automatically find your character's skill bonus from your imported sheet and add it to the d20 roll, along with any bonus you provide.

### Combat Macros

For combat, there are two primary macros: `ratk` for ranged attacks and `matk` for melee attacks. These are more complex and can include several arguments to define the attack.

**Usage:**
> ```
> [ratk "[target_alias]" atk="[bonus]" wpn="[damage_dice]" dmg="[bonus]"]
> [matk "[target_alias]" atk="[bonus]" wpn="[damage_dice]" dmg="[bonus]"]
> ```

* **`[target_alias]`**: The name of the creature you are attacking. Must be in quotes.
* **`atk`** (optional): Any situational bonus or penalty to your attack roll.
* **`wpn`** (optional): The damage dice of your weapon. Defaults to `3d6` for ranged and `1d4` for melee if not specified.
* **`dmg`** (optional): Any additional flat damage bonus (e.g., from a feat or special ability).

> **Example of a Ranged Attack:**
> *Vosk fires his heavy blaster pistol at a guard, aiming carefully.*
> ```
> [ratk "npc1" atk=2 wpn=3d8]
> ```
> This command will roll a d20, add Vosk's `rangeatk` bonus from his sheet, add the +2 situational bonus, and compare it to the target's Reflex Defense. It will then roll 3d8 plus Vosk's `rangedmg` bonus for damage.

---

## Managing Your Character

### Viewing Your Details
To see a summary of the character sheet you imported into the bot, including your stats, color, and Auto Dialog channels, use the following command:
> ```
> sage!pc details
> sage!pc status
> ```

Alternatively you may use your alias as a shortcut.
> ```
>sage!varda
>```

### Updating Your Character
You can update parts of your character profile, like your display alias or color, directly in Discord without needing to re-import your sheet. Character Options are detailed [here](https://github.com/rpg-sage-creative/rpg-sage/wiki/Character-Options).
> ```
> sage!pc update alias="Scoundrel"
> sage!pc update color="#01AB99"
> ```

Alternatively you may use your alias as a shortcut.
> ```
>sage!varda color="#01AB99"
>sage!varda hp+=20 ct++
>```