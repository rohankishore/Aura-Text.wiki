# How can you customize Aura Text?

As of now (v2.1), the only way to customize Aura Text is to use the `Preferences.py` and `themeing.py` files. I'm actively building a UI for the settings menu. Till then, editing these files are the only way. There's an detailed tutorial below.

# What can you customize?

- Font and Font Size
- Keyboard Bindings
- Syntax Highlighting Colors
- Whether to show line numbers or not (Same can be done with Highlighting too)
- Change active programming language  (This changes highlighting too)

(More coming soon)

# Preferences and Themeing : Detailed Tutorial
Feeling hard trying to edit the files? Or did you messed up the entire file and Aura Text isn't booting up? Well, this section will get you covered. At first, we'll discuss how to edit the file, and then how to restore default settings, in case if you messed up something.

## How to Edit?
The `Preferences.py` file should be written to a new tab in Aura Text if you click "SETTINGS" from the PREFERNCES menu, and `themeing.py` if you selected "THEMEING" from the PREFERNCES menu.

- Do not remove strings (double quotes) if it's already there. Eg: "on" is the correct setting, not (on).
- Always replace the existing `Prefernces.py` or `themeing.py` with the file you edited. These two files can be found in the same folder where Aura Text is situated.
- For anything related to colours, only HEX is supported. If you want to get the HEX value of an color, visit https://www.color-name.com/
- There are comments (sentences starting with """ or #) for every setting. Read those. 
- If you see a setting with the toggle "on" , then the toggle to disable the setting will be "off" (spellings and cases are important).
- Fonts are case sensitive. Correct: Consolas | Incorrect: conSolas / consolas / cOnsolas ..... 
- While editing the programming language, make sure to keep the language name in smaller case (as mentioned in the comments).

## Messed Up? Here's how to reset to the default settings
Don't be ashamed. We've all been there once. Let's reset to the default settings now.

- Visit the Aura Text GitHub Repo (this repository)
![image](https://user-images.githubusercontent.com/109947257/232695447-59543cfd-8f3e-4235-b746-4356edc9cad7.png)

- Download the source code by clicking on `Code` and then `Download ZIP`

- Extract the ZIP File from your downloads folder.

- When you open the folder, there'll be another folder named `Aura-Text-main`. Open it.
![image](https://user-images.githubusercontent.com/109947257/232696056-51d01010-37f3-4fcf-89c2-4a28fc6a7df0.png)

- You'll see another folder called `auratext` after opening `Aura-Text-main`. Again, open this folder too.

- You're almost there. Now copy the `Prefernces.py` or `themeing.py` file and then paste it to the folder where Aura Text is installed. Replace the files if asked to.

Voila! You just reverted everything back to normal. If this too seems tough, then it's better to just reinstall Aura Text.