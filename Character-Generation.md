## Character Creation Rules

Please follow these guidelines when creating or finalizing your character for the campaign.

### Core Statistics

* **Ability Scores:** Use a **32-point buy** to determine your starting ability scores before applying any racial modifiers or level-based increases.

* **Hit Points:** You will take the **maximum possible result** for Hit Points at every level.

* **Base Attack Bonus (BAB):** For multiclassing, BAB will be calculated by adding the fractional values from each class. Classes with a three-quarters progression (Scout, Scoundrel or Noble) contribute +0.75 BAB per level.
    * *Example: A Scoundrel 3 / Noble 1 would have a total BAB of +3 (0.75 + 0.75 + 0.75 + 0.75), not +2.*

### Story Elements

* **Backgrounds & Destiny:** This campaign uses a combination of the Background and Destiny systems. Please refer to the [House Rules & Rulings](https://github.com/alicia86/SW_ForgottenOnes/wiki/House-Rules-&-Rulings#backgrounds-and-destiny) page for a detailed explanation.

### Equipment & Starting Wealth

* **Starting Credits:** Your starting credits are calculated with the following formula: `(Max starting credits for your 1st-level class) + ((Your Level - 1) x 2,000)`.
    * The Noble's "Wealth" talent is not permitted for starting characters.

* **Signature Item:** To help ground your character in their personal history, each player may select one **Signature Item** to start the game with. This item is considered a free part of your character's background and does not count against your starting credit expenditure. The intent is to provide a piece of gear that is narratively significant to your character's journey.
    * **Narrative Connection:** The item must be something that can be explained by your character's history and concept.
    * **Portability:** It must be a single item that your character can carry on their person.
    * **GM Approval:** To ensure game balance, please clear your chosen signature item with the GM.

### Allowed Sources

* **Sourcebooks:** You may use abilities, feats, equipment, and other options from **any** official Star Wars Saga Edition sourcebook.

* **Citation Required:** When you finalize your stat block, please include a list of any non-Core Rulebook sources used for your talents, feats, equipment, etc. This helps the GM quickly reference the material.

## Character Sheet

We will be utilizing a customized Google Sheets character sheet to manage all character stats and progression. This sheet is largely automated to make character management as simple as possible.

### Initial Setup

Please follow these steps to get your personal character sheet set up:

1.  **Open the Template:** Click the link below to access the master character sheet template.
    * [Star Wars Saga Edition Character Sheet (with RPG Sage integration)](https://docs.google.com/spreadsheets/d/12ZZCw1hC2Xun_yhsAqEuBj60kf7mo5W6hTGdKhfae_k/edit?usp=sharing)
2.  **Make Your Own Copy:** In Google Sheets, go to `File > Make a copy`. Please name your new file something clear, like `[Your Character Name] ([Player Name]) - Forgotten Ones`.
3.  **Share with the GM:** Share your new, personal sheet with me (I will provide you my email) and grant me **Editor** rights so I can assist with any updates if needed.

---

### House Rule Modification: Athletics Skill

In this campaign, we are consolidating the **Climb**, **Jump**, and **Swim** skills into a single skill: **Athletics (Strength)**. To reflect this on your character sheet, you will need to make the following manual adjustments:

**1. On the `Stat Calculation` Tab:**
* Locate the "Climb" skill in the skills list (row 30).
* Rename the cell `Climb` to **`Athletics`**.
* Find the "Jump" and "Swim" rows (35 and 50). Select the cells and use the strikethrough formatting option to cross them out.
***Don't delete the rows as this will impact the formatting of the Sheet.***

**2. On the `Character Sheet` Tab:**
* Repeat the process on this sheet for **Climb** (H24), **Jump** (H29), and **Swim** (H44). 
***Don't delete the rows as this will impact the formatting of the Sheet.***


<details>
<summary><b>Optional Tweak for Advanced Users</b></summary>

For those comfortable modifying the sheet further, you can also clean up the `SageImport` tab to reflect this change. This is not required but helps keep the sheet tidy.

* Navigate to the `SageImport` tab.
* In row 1, find the header for **Climb** and rename it to **Athletics**.
* You can then select and delete the columns for **Jump** and **Swim** entirely.

</details>

---

### Filling Out Your Sheet: A Step-by-Step Guide

This character sheet automates many of your stats. For the formulas to work correctly, please follow this general workflow on the **`Stat Calculation`** tab.

**Step 1: Set Your Ability Scores**
* Navigate to the **`Stat Calculation`** tab.
* In the **Abilities** section at the top, enter your base scores determined by the 32-point buy.
* In the row below, enter any modifiers from your chosen species. The sheet will automatically calculate your final scores and modifiers.

**Step 2: Enter Your Starting Level Information**
* Find the main **Level** section, which is located to the right of the **Defenses**, **Attacks**, and **Armor** sections.
* In the row for **Lvl 1**, enter your chosen starting Class, your maximum starting Hit Points (HP), and your Base Attack Bonus (BAB) for that class level (e.g., +1 for Jedi/Soldier, +0 for Noble/Scoundrel/Scout).
* The sheet uses this information to calculate the **total number of trained skills** you are allotted at creation.

**Step 3: Select Your Skills**
* Now, find the main **Skills** list.
* If your character receives any bonus trained skills (for example, from being a Human), find the `Number of bonus skills` field at the bottom of the **Skills** list and add this to your total allotment.
* Select your skills by **checking the box** in the "Trained" column until you have reached your skill limit.
    * **Please Note:** At 1st level, you may only select skills that are on your starting class's skill list. To train a skill not on your class list (a cross-class skill), you must take the **Skill Training** feat. You can also gain additional trained skills by increasing your Intelligence modifier at later levels.

**Step 4: Log Your Level 1 Choices**
* Finally, scroll to the **Level Breakdown** section at the bottom of the tab. This section is a blank, free-form area for you to use as a detailed logbook.
* Record the specific **Feats**, **Talents**, and other Special abilities (like Force Powers) you chose for your 1st level.
* You can organize this section however you wish. For example, you could log your entries by character level  or by class level 

_Character Level Example:_

![character level](https://github.com/user-attachments/assets/e7089ccc-fc07-4513-8801-6ef8284f4b75)

_Class Level Example_

![class level](https://github.com/user-attachments/assets/e8333d37-9224-4172-b8b2-03e684ebac4b)


**Continuing Progression**
As you advance your character, simply repeat the process: add a new line in the main **Level** section for your new level's Class, HP, and BAB, and then add a corresponding entry in your **Level Breakdown** log to detail the new abilities you've chosen.

**Step 5: Finalize Your Character Sheet Tab**
* Once the **`Stat Calculation`** tab is complete, navigate to the main **`Character Sheet`** tab. This sheet is designed to be your primary, at-a-glance reference during gameplay.
* **Profile Information:** Fill out the character profile information at the top of the sheet (Name, Species, Destiny, etc.).
* **Manual Entry:** While most stats are auto-filled, please fill in any light yellow fields that remain empty.
* **Reference Sections:** To create a "one-stop shop" for use during play, manually enter the details for your **Weapons, Combat Notes, Talents, Feats, Special Qualities,** and **Special Actions** into their designated boxes.

### Equipment Tracking

**Please Note:** Character equipment, gear, and credits will **not** be tracked on your individual Google Sheets character sheet.

Instead, all inventory will be managed collectively in a shared Master Equipment document. This allows us to easily track shared party loot and view everyone's gear in one central location.

* **Master Document Link:** [Master Equipment & Inventory Sheet](https://docs.google.com/spreadsheets/d/1BFJhonooabILM-Fi5beo7RFAzvPpHxCSuvxwt_h_Gn4/edit?usp=sharing)

To be granted editing access, please DM me the email address associated with your Google Account.

### Example

If you would like to see how a completed sheet looks for reference, you can view an example here:
* [Example Character Sheet](https://docs.google.com/spreadsheets/d/1TLkhflw0RrX1w1aoOT48vVEjL7QigvjXkpa73ICUxcc/edit?usp=sharing)

### Importing Your Character into Discord (RPG Sage)

To use RPG Sage's dialog features—which allow you to post in-character with your name and avatar—you first need to import your character sheet into the bot. Please follow these steps carefully once your character sheet is complete.

**IMPORTANT NOTE:** *Please wait for the GM to verify your sheet before performing your first import.*

#### **Prerequisites**
Before you begin, make sure you have done the following:
1.  Your **`Stat Calculation`** tab should be completely filled out with your character's final stats, abilities, and details.
2.  On the **`Stat Calculation`** tab, find the **RPG Sage Settings** section at the top and fill it in. Your `PC Name` and `Player ID` (your Discord username) are required.

![image](https://github.com/user-attachments/assets/628a06ad-4a19-403f-93ab-5a166a7e9ebf)


---
#### **Step 1: Generate Your Character's TSV Link**

This process will publish a special, read-only version of your import data to a private web link that only the bot can use.

1.  Navigate to the **`SageImport`** tab on your character sheet and briefly verify that the information listed there appears correct. This tab automatically pulls data from the rest of your sheet.
2.  In the Google Sheets top menu, go to **`File > Share > Publish to web`**.

![image](https://github.com/user-attachments/assets/0e2e48f1-aea8-49b9-b3a3-0c080b05271d)

3.  A new window will pop up. Configure the following settings:
    * In the first dropdown menu under "Link", instead of "Entire Document", select the **`SageImport`** tab.
    * In the second dropdown menu, instead of "Web page", select **`Tab-separated values (.tsv)`**.

![image](https://github.com/user-attachments/assets/2342e894-17c2-4c1b-b2a7-937c10adac34)

4.  Click the green **Publish** button. A confirmation box will ask if you are sure; click **OK**.

![image](https://github.com/user-attachments/assets/6ee5d9be-ef09-4014-8159-2cae48efc971)

5.  Another box will appear with the generated link. Copy this entire URL.

#### **Step 2: Import Your Character into Discord**

1.  Navigate to the appropriate channel in our Discord server ([`#FO_OOC > Sage Playground`](https://discord.com/channels/661388927734775859/1380890355171594292)).
2.  Type the following command, pasting the URL you copied in the previous step:
    ```
    !pc import tsv="[paste your TSV link here]"
    ```
3.  RPG Sage will process the file and should give you a success message. Your character is now imported! You can test it by posting a message in the [`#FO_OOC > Sage Playground`](https://discord.com/channels/661388927734775859/1380890355171594292) thread, starting your post with `pc::`.

## Resources
* [PDF Books](https://1drv.ms/f/c/8879e7d5d645bfea/Euq_RdbV53kggIg6DQAAAAABSar1TiejN2i0MF6Xq8sAZA?e=VG0mDH)
* Saga Index (4.0) [Excel (.xls)](https://1drv.ms/x/c/8879e7d5d645bfea/Eeq_RdbV53kggIjaJwAAAAABMdGm8prgTyO2wHV6nASm9w?e=pPBT1e) | [Google sheets](https://docs.google.com/spreadsheets/d/1XCxcnhSBe_3wy4u--ss-2rMyJB557TzOHlNxM_Kjpo0/edit?usp=sharing) - This Excel-based file is an extensive index and reference document. It contains a massive, sortable database of game elements, including melee and ranged weapons, armor, equipment, vehicles, starships, NPCs, droids, and beasts
* Saga Character (4.0) [Excel (.xlsm)](https://1drv.ms/x/c/8879e7d5d645bfea/Eeq_RdbV53kggIjZJwAAAAAB2yspYBqEB-xAvNuyLI01TQ?e=pybxO8) | [Google sheets](https://docs.google.com/spreadsheets/d/1WWtCkd8Yz05A5T3OyyssFwvQKr3r34DXPfkMVcPydAs/edit?usp=sharing) - This Excel-based file is a comprehensive character creation tool. It includes tabs for species, feats, talents, skills, Force powers, and more.
* [Errata](https://1drv.ms/b/c/8879e7d5d645bfea/EaM4ESaRz-xMm6wtOWGc0OABJhgI3hSQgq_tnZUp4vjTRw?e=EH5901)
