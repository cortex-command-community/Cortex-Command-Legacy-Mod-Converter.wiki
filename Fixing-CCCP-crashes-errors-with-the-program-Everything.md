| ![Alt Text](https://i.imgur.com/WXZ09s2.png) |
| :---: |
| Let's say you've converted your old mod, but Cortex Command still crashes with the converted mod. |

| ![Alt Text](https://i.imgur.com/vliMjVg.png) |
| :---: |
| The first thing you should do is open up the program *Everything*, which is used to search for any file on your computer, while also being much faster than Windows's standard File Explorer program. |

| ![Alt Text](https://i.imgur.com/bLXi1qv.png) |
| :---: |
| You can now click the `Search` button at the top of the program, then `Advanced Search...`, and then you can type what you want to search in the `all these words:` field. If the your search result should contain multiple keywords, you can just place a space character between those keywords. |

| ![Alt Text](https://i.imgur.com/spZ8Wp8.png) |
| :---: |
| As you can see, there are way too many results for this search, so we'll have to narrow down the search. |

| ![Alt Text](https://i.imgur.com/mjQTNKS.png) |
| :---: |
| By adding the `Ronin.rte\` keyword (the `\` is really important to indicate it's a folder!) there's only a single search result left, which is our new path we were looking for. You can verify if this path leads to the same image as the original, Steam version of Cortex Command did if you want to make extra sure this is correct. |

| ![Alt Text](https://i.imgur.com/dpuTSvO.png) |
| :---: |
| Open `conversion_rules.py` with any text editor of your choice, and add `'': ''`, somewhere in the `conversion_rules` dictionary. In the left set of `''` you want to add the old path which couldn't be found, which should have been mentioned in your error. In the right set of `''` you want to add the new path you've obtained with *Everything*. |

Running `gui.py` should now automatically fix the error for you by replacing any mention of `Ronin.rte/Effects/Gibs/GibA.bmp` with `Ronin.rte/Devices/Shared/Gibs/WeaponGibA.bmp`. There are several reasons why it's smart to create a case in the dictionary, instead of manually replacing stuff in legacy mods:
* You'll be able to create a Pull Request on GitHub of the conversion cases you added, which can then be used by the rest of the community.
* If you manually mass replace stuff you might change your mind later on and find yourself unable to revert the mass replacement you made.