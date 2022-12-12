To configure Aura Notes, there's a Settings menu built into the app itself.

![image](https://user-images.githubusercontent.com/109947257/207068058-4b2a575d-a2bd-4b0c-b597-4c5800c771c9.png)

But if something is wrong, then there's a way for you to change Aura Notes's settings. Here's how:

1. Open the .zip file in which the `main` (It'd be `Aura Notes` if >1.0.8) file is stored. Now you'll have to search for the file in which the config for your desired setting(s) contain(s):

`synhigh.txt`   -- Syntax Highlighting

`theme.txt`    --  Themes

`tabnumber.txt`    --  Number of Tabs

`auto_intend.txt`    --  Auto Indent


2. Now, open the file in which you want to change the setting. Here's a table with on/off values


| Feature  | On Value | Off Value |
| ------------- | ------------- | ------------
| Syntax Highlighting  | `stx` | blank file |
| Auto Indent  | `on`  | `off` |

Now there's a difference in both `themes.txt`  and  `tabnumber.txt` .

For themes,

`dark`  -  Dark Mode

`light`  -  Light Mode

`hct`  -  High Contrast

**And for tab numbers, type the number of spaces you want to insert when pressing the tab key.**

I hope this was helpful for some of you who were facing issues with the Settings page. If you face any issue, report it in the `Issues`  page and I'll try to fix it.