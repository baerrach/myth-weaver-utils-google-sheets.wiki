This command will create the `Summary` spreadsheet.

From the `Myth-Weavers` menu, select `Create dossier summary (using all "Characters")`. It will use the cached copy of the Myth-Weavers character sheet in the `Sheet Data` field of the `Characters` spreadsheet.

For each character on the `Characters` spreadsheet it will create a row where the first column will contain the character's name, and the second column will contain a summary of all skills (in alphabetical order) that exceed the hard-coded value defined in `DossierSummary.gs MINIMUM_SKILL_LEVEL` see [How To Contribute](https://github.com/baerrach/myth-weaver-utils-google-sheets/wiki/How-to-contribute) for more details on how to make changes to the code.

If no character has a skill value that exceeds the `MINIMUM_SKILL_LEVEL` then a final row is created named `Deficiencies` and it will contain each skill with its best value.

This spreadsheet is useful for pasting into a Myth-Weavers thread to discuss character's skill selections. Both to avoid overlaps in skills and areas that have deficiencies.