This command will create a `Statblock` spreadsheet.

On the `Characters` spreadsheet, select any cell within the row that contains the `Sheet Id` of the character whose statblock you want generated. From the `Myth-Weavers` menu, select `Create statblock for character ("Characters:active row")`. This will download a fresh copy of the Myth-Weavers character sheet, and update the cached copy in the `Sheet Data` field of the `Characters` spreadsheet.

A column, in the same order as the `Characters` sheet, will be created with the character's name and the next row will contain the enhanced statblock. This statblock is an amalgam of the Pathfinder sheet and Pathfinder Experimental Sheet basic statblock, plus Racial Traits, Traits, Drawbacks, Class Features, Languages, Feats, Skills, Spells, Daily Powers, and anything in the additional information text field.

# Overview

As a player, I was creating overly elaborate statblocks. The ones that come with the myth-weavers sheets via `Generate Statblock` have a great overview, but I found for my preferred posting style (and especially across multiple games) I liked to be reminded of what my character can do which was easily visible when I preview the post. I also found it great to be able cut and paste key information from the statblock for inclusion in OOC/action spoiler tags. And depending on the GM having everything 'in the post' instead of on another page was a handy reference.

But creating this enhanced statblock was a major manual chore. Since I had started creating Dossier Dominator, and it already had the character details locally, extending it to support statblock generation was not too difficult.

Finding the correct grouping of tags to use in statblock commands can sometimes take a bit of work as the wording may not match the d20pfsrd page identically. Additionally some commands require additional categories that are not obvious form the d20pfsrd page, so searching through the spreadsheet database is the only option, but once found this process will save a lot of time. Some of the databases may not have the information that you require. If that is the case then please update your local copy and then submit a bug request with a link to the data you have added. The `classdb` is the currently the least complete.

## Myth-Weavers sheet support

Both the Pathfinder and Pathfinder Experimental sheets are supported.

This document will refer to the names of fields from the Experimental sheet.

## Handling of text

The statblock generation takes data from almost every part of the character sheet, the ones that have magic handling are "Feat/Class Features/Abilities", "Spells & Powers", and ["Equipment" - not yet implemented See Issue](https://github.com/baerrach/myth-weaver-utils-google-sheets/issues/2).

The two types of magic handling are Statblock Commands and Adjustments.

## Statblock Commands

Commands are text surround by {}s and are handled specially by this system, often there will be multiple components to the command and these will be separate by :s. See the following sections for a complete list of the commands.

## Adjustments

Adjustments are text starting with + and are attached to the specified field. Adjustments can be marked as optional and these will be displayed in the OOC comments as values within ()s. This system calculates fields using their rules based formulas and compares the value to the Myth-Weaver total fields, any discrepancies are noted as warnings in the statblock output.

Adjustments are valuable as they show **how** the total value is calculated. On the Myth-Weaver sheets you have limited options in specifying adjustments. This is especially limiting when there is more than one "misc" adjustment and something changes, knowing how to change the "misc" field becomes complicated. The Myth-Weaver sheet also has no understanding of adjustments granted when certain conditions are met. If you have provided the adjustment correctly on your character sheet, then the statblock generator will include the bonus in the totals between ()s to indicate that it is optional, as well as in the OOC block which describes how the total was calculated.

# Traits

All traits are of the form `{Trait:<type>:<category>:<name>:<selection>}` where type, category, and name must match values in the `traitsdb`, and selection is an optional value.

Each of the trait blocks "Racial traits", "Traits", and "Drawbacks" will use the `selection` as the text to display in the statblock as OOC text, and the OOC message will be the `Description` field of the `traitsdb`. If there was a selection then that will be appended to the OOC message block as well.

All of these are defined in the "Feat/Class Features/Abilities" character sheet.
    
## Racial Traits

This is a list of all your race's special features. 

*This is the second most incomplete data set.* The maintainer, jreyst@gmail.com, may not want to include the race traits in his traits database. I've yet to hear back from my request. If he is not interested then I will separate that information out into another spreadsheet and maintain it myself.

Racial traits are of the form `{Trait:Racial:<race>:<racial feature>}`. The racial feature should match the wording on the d20pfsrd page for that race.

## Traits

This is a list of all your non-race traits.

Traits are of the general form `{Trait:<type>:<category>:<name>:<selection>}`.

The best way to find the correct type and category is to search the spreadsheet for the name of the trait.

## Drawbacks

This is a list of your drawbacks.

*This is an incomplete data set.* [Issue: Add drawbacks](https://github.com/baerrach/myth-weaver-utils-google-sheets/issues/37)

Drawbacks are of the form `{Trait:Drawback::<name>}`. **Note**: Category is left empty.

# Class Features

Class features are of the form `{Class:<class>:<feature>:<selection>}` defined in the "Feat/Class Features/Abilities" character sheet. The values for class and feature must match values in the `classdb`, and selection is an optional value.

*This is an incomplete data set.*  [Issue: Additional classes in the classdb](https://github.com/baerrach/myth-weaver-utils-google-sheets/issues?q=is%3Aissue+%22in+classdb%22+is%3Aopen)

If you have multiple classes then they are sorted alphabetically.

Archetypes are handled by placing the archetype as a suffix to the class in ()s. e.g. "Investigator (Sleuth)".

# Languages

No magic handling.

Taken directly from the "Languages" text blocks of the character sheet and are presented in the same order as entered on the character sheet.

# Feats

Feats are of the form `{Feat:<type>:<name>:<selection>}` defined in the "Feat/Class Features/Abilities" character sheet. The values for type and name must match values in the `classdb`, and selection is an optional value.

The best way to find the correct type is to search the spreadsheet for the name of the feat.

# Skills

Skills are taken from the "Skills" section of the character sheet. Only the total value is used from the sheet as this value is recalculated as per the rules formula, and includes any adjustments.

Skills are broken into three sections in the statblock; trained, untrained, and unusable (any skill that requires training before it can be used; generally with a maximum check DC)

## Trained/Untrained Skills

The default list of trained skills is: "Disable Device", "Handle Animal", "Knowledge (Arcana)", "Knowledge (Dungeoneering)", "Knowledge (Engineering)", "Knowledge (Geography)", "Knowledge (History)", "Knowledge (Local)", "Knowledge (Nature)", "Knowledge (Nobility)", "Knowledge (Planes)", "Knowledge (Religion)", "Linguistics", "Profession", "Sleight of Hand", "Spellcraft", "Use Magic Device"

Many classes have abilities that can adjust this list.

In the "Feat/Class Features/Abilities" section you can specify `{Trained Skills:-<skill name>:+<skill name>:...}`

Where 
* -\<skill name\> removes the skill from the list requiring training.
* +\<skill name\> adds the skill to the list requiring training.

Each skill to adjust is separated via ":"

# Spells

Spells are taken from "Spells & Powers" of the character sheet.

These take one of two forms:
* Statblock commands
* Spell definitions

## Statblock commands

Are contained within {}s as defined earlier.

### Define the spell casting class details 

Spell casting class details are of the form `{<classname>:Type:Arcane || Divine:Prepared || Spontaneous}`.
e.g. {Wizard:Type:Arcane:Prepared}, {Cleric:Type:Divine:Prepared}, {Sorcerer:Type:Arcane:Spontaneous}

Once the classname has been defined it will be used as the default classname in spell definitions.

The format of the statblock for spells differs whether it is Prepared or Spontaneous.

If no spell casting class details are defined a reasonable statblock is generated but spell levels can not be auto-located in the `spellsdb`.

### Example Prepared statblock

**_Spells_**:  
**Wizard (Arcane Prepared)**  
**Wizard Level 0** (DC 14) Spells per day 3, Bonus spells 1:  
\- used /- available **Daze** *enchantment (compulsion) [mind-affecting]*  
\- used /- available **Ghost** *Sound illusion (figment)*  
\- used /- available **Prestidigitation** *universal*  
**Wizard Level 1** (DC 15) Spells per day 1/Arcane School 1, Bonus spells 1:  
0 used /1 available **Obscuring Mist** *(Arcane School) conjuration (creation)*  
1 used /2 available **Sleep enchantment** *(compulsion) [mind-affecting]*  

### Example Spontaneous statblock

**_Spells_**:  
**Sorcerer (Arcane Spontaneous)**  
**Sorcerer Level 0** (DC 14) Spells per day -, used 0:  
\- used **Daze** *enchantment (compulsion) [mind-affecting]*  
\- used **Detect Magic** *(divination)*  
\- used **Ghost Sound** *illusion (figment)*  
\- used **Prestidigitation** *universal*  
**Sorcerer Level 1** (DC 15) Spells per day 4, Bonus spells 1, used 1:  
0 used **Obscuring Mist** *conjuration (creation)*  
1 used **Sleep** *enchantment (compulsion) [mind-affecting]*

### Example default statblock

**_Spells_**:  
**Unknown Level 0** (DC 14) Spells per day 3, Bonus spells 0:  
\- used **Daze** *enchantment (compulsion) [mind-affecting]*  
\- used **Detect Magic** *(divination)*  
\- used **Ghost Sound** *illusion (figment)*  
\- used **Prestidigitation** *universal*  
0 used **Obscuring Mist** *conjuration (creation)*  
1 used **Sleep** *enchantment (compulsion) [mind-affecting]*

**Note**: Any lines that are are not identifiable as spells still get bolded like a spell. The "Mem" value of the character sheet is at the beginning of the line. Everything is under "Unknown Level 0" which means the spell meta data for per day, bonus spells, and save dc are not includable for higher levels.

## Spell definition

Spell definitions are of the form `<name>:<note>:<classname>` where note and classname are optional. Most of the time just the spell name is needed. **Note**: no {}s are needed for spell definitions.

If note is specified then it will be appended to the name in the statblock. This is useful for when an ability increases the DC of the spell, or maybe the duration.

Once the spell casting class details are defined then this will set the default classname for all spell definitions. You will only need to specify a classname if you are somehow able to cast spells from different classes; e.g. multi-classing, an archetype ability, or gestalt.

The `# Cast/Mem` or `Mem` field is of the form `<# Cast>/<Memorized>` where both of these values can be anything you want. You will often want them to be numbers for most spells, and for cantrips/orisions that you can cast infinitely something like `-/-`, or `~/~`.

# Dailies

Dailies are of the form `{Daily:<name>:<used>/<available>:<note>}` where note is optional and defined in the "Feat/Class Features/Abilities" character sheet.

# Adjustments

Anything that has a 'value' should be adjustable, but right now this system might not yet support it (e.g. HP is not adjustable).

All adjustments are specified in the "Feat/Class Features/Abilities" character sheet and start with `+` or `-`.

The format of adjustments is `+<value>:<to>:<reason>:<conditional>` where value is the amount to adjust, to specifies what will be adjusted, the reason for the adjustment, and if any value is specified for conditional then the adjustment won't be part of the base calculation and will be shown in the statblock surrounded by ()s.

If the amount to adjust is an ability, then the ability modifier will be used as the amount to make an adjustment. e.g. +Int:Concentration:Wizard will use the Int ability modifier to adjust concentration with a reason "Wizard".

## AC

AC adjustments will automatically calculate AC, flat-footed, and touch.

Any item in the "Armor / Protective Items" character sheet that is marked as worn will be included in the calculation. Dex bonus is properly capped using the values defined in the item.

If the reason for the adjustment is not "Natural" then it will also be included in the touch calculation.

## Concentration

[Concentration checks](http://www.d20pfsrd.com/magic#TOC-Concentration) require you to specify all the adjustments, as there is no way for the system to determine what your caster level is from the Myth-Weavers character sheet.

## CMB and CMD

Adjustments can be made to CMB and CMD.

## Initiative

Initiative will automatically add the Dex modifier to the formula. You only need to provide any additional adjustments.

## Size

No magic handling.

Taken directly from the size field on the character sheet.

This will automatically adjust AC, Fly and Stealth skills, CMB uses Dex instead of Str when Tiny or smaller, and CMD.

## Any saving throw

Adjustments can be made to Fort, Ref, and Will.

## Any skill

All skills will automatically add the class skill bonus, the numbers of ranks, the correct Ability modifier, and any Armor Check Penaly all defined on the character sheet. The misc field is ignored, you will need to add these as adjustments.

To adjust a skill use the skill name as the value for "to".

**Note**: If the "to" matches the start of the skill then it will apply to all matches. 

e.g. `+1:Knowledge:Bardic Knowledge` will apply an adjustment to all Knowledge skills.