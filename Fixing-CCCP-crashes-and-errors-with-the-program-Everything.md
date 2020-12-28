Let's say you've converted your old mod, but CCCP still crashes.

![Alt Text](https://i.imgur.com/WXZ09s2.png)


The first thing you should do is open up the program *Everything*, which is used to search for any file on your computer, while also being much faster than Windows' standard File Explorer program.

![Alt Text](https://i.imgur.com/vliMjVg.png)


You can now click the `Search` button at the top of the program, then `Advanced Search...` and then you can type what you want to search in the `all these words:` field. If your search result should contain multiple words you can place a space character between those words.

![Alt Text](https://i.imgur.com/bLXi1qv.png)


As you can see, there are way too many results for this search, so we'll have to narrow down the search.

![Alt Text](https://i.imgur.com/spZ8Wp8.png)


By adding `Ronin.rte\` (the `\` is really important to indicate it's a folder!) to the right of `pre2\` we make sure we're only looking in the Ronin faction's folder. Now there's only a single search result left which is coincidentally the new path we were looking for. Keep adding search parameters you know are relevant until you're left with only a few files in case you are following this tutorial and are left with a lot more results.

![Alt Text](https://i.imgur.com/mjQTNKS.png)


Open the ConversionRules folder and open whatever JSON file that seems relevant to the CCCP crash message/error you're getting.

Open any of the JSON files in the `ConversionRules` folder and add the line `"": "",` in a similar manner to how the other lines are placed.

You can then start putting the legacy CC word/path that should've been mentioned in your crash message/error between the left quotation marks. Put the new CCCP word/path between the right quotation marks that you obtained using the program Everything.

The converter will now know how to apply one more conversion rule. Start the converter once more and you'll see that the crash/error should have disappeared. Repeat this process until the mod is fully converted and playable with no console errors (to check for console errors press the `` ` `` key in CCCP).

![Alt Text](https://i.imgur.com/UKEoskx.png)


The converter should now automatically fix the error for you by replacing any mention of `Ronin.rte/Effects/Gibs/GibA.bmp` with `Ronin.rte/Devices/Shared/Gibs/WeaponGibA.bmp`. There are several reasons why it's smart to create a case in the dictionary, instead of manually replacing stuff in legacy mods:
* If you manually mass replace stuff you might change your mind later on and find yourself unable to revert the mass replacement you made.
* You'll be able to create a Pull Request on GitHub of the conversion cases you added, which can then be used by the rest of the community.
* It works across all of your mods at once, so you'll never have to mass replace this single specific error yourself.