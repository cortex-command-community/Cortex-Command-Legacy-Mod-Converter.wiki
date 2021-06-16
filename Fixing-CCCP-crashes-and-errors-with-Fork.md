# Disclaimer
This page was put together in a few minutes, I'll improve it soon.

Feel free to ask MyNameIsTrez for clarification in the Discord server for the time being.


# Intro
So let's say CCCP gives you this error:

![image](https://user-images.githubusercontent.com/32989873/122247185-7748b700-cec7-11eb-8483-accefa3da47b.png)

To figure out how to fix this error, you'll have to download [Fork](https://git-fork.com/) - it's like GitHub Desktop and allows searching across all commits.


Clone the data repository. The data repository contains the images, INI, lua, etc, while the source repository contains the C++ code.

![image](https://user-images.githubusercontent.com/32989873/122247231-7fa0f200-cec7-11eb-927a-834c4ac27441.png)


Then paste this URL in this field:
https://github.com/cortex-command-community/Cortex-Command-Community-Project-Data

![image](https://user-images.githubusercontent.com/32989873/122247259-83cd0f80-cec7-11eb-8a1f-ac11bdd43580.png)


Press this search icon that's found on the left side of this program. You'll have to do this every time you reopen Fork.

![image](https://user-images.githubusercontent.com/32989873/122247287-87f92d00-cec7-11eb-8517-9f14734a98e9.png)


On the right side of the screen change the default Commit Message setting to Diff Content.

You'll have to do this every time you open Fork.

![image](https://user-images.githubusercontent.com/32989873/122247364-947d8580-cec7-11eb-8dd0-3d6d8b8f0dd8.png)


Enter whatever you want to search for in the search field and hit the Enter key on your keyboard to search across all commits.

**Note that this program won't find what you're looking for if you don't use the exact right capitalization!**

So as an example, `browncoat` doesn't work, while `Browncoat` does work. This is because the faction is called `Browncoats` with a capital `B`, not `b`.

![image](https://user-images.githubusercontent.com/32989873/122247317-8cbde100-cec7-11eb-908f-0842aa5455a9.png)


So the one problem with Fork is that when you type a thing to look for it doesn't only show you the file containing that thing, it shows you all changed files in that same commit too

![image](https://user-images.githubusercontent.com/32989873/122247434-9e9f8400-cec7-11eb-96bb-34cee05a166e.png)

If you have a really long list of files and you're overwhelmed, take a step back and realize that with "browncoat fuel bomb burst" you should probably look for a file with a similar name, and in this case FuelBomb.ini was indeed the relevant file:

![image](https://user-images.githubusercontent.com/32989873/122247206-7c0d6b00-cec7-11eb-95ec-5cfdbc617257.png)


If you don't want to be blinded by light mode Fork, click Tools -> Options and set the Theme to Dark.

![image](https://user-images.githubusercontent.com/32989873/122247462-a52dfb80-cec7-11eb-9fbb-72a25ed063e6.png)

![image](https://user-images.githubusercontent.com/32989873/122247485-a95a1900-cec7-11eb-85b9-1fbe074203d6.png)
