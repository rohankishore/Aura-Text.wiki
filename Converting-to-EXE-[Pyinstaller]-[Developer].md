So you made all the changes you need and now you want to convert the app to a .exe file? Well, I gotchu. Here's everything you need to know about converting the main.py to an .exe

# Complete Tutorial

- First, open the dir where your.py file is stored and open a terminal/PowerShell in that folder.

## - Now type the following command:
`pyinstaller --noconfirm --onedir --windowed --add-data "C:/Users/<your PC name>/AppData/Local/Programs/Python/Python310/Lib/site-packages/customtkinter;customtkinter/" --add-data "C:/Users/<your PC name>/AppData/Local/Programs/Python/Python310/Lib/site-packages/customtkinter/assets/themes/blue.json;." --add-data "C:/Users/<your PC name>/AppData/Local/Programs/Python/Python310/Lib/site-packages/customtkinter/assets/themes/dark-blue.json;." --add-data "C:/Users/<your PC name>/AppData/Local/Programs/Python/Python310/Lib/site-packages/darkdetect;darkdetect/" --hidden-import "darkdetect" --hidden-import "pyperclip" --hidden-import "wikipedia" --hidden-import "pyttsx3"  "<path to the python file>"`

It should look something like this:

![image](https://user-images.githubusercontent.com/109947257/205477700-089638d1-7480-444a-bba8-4b96ff594f43.png)

Since we're using customtkinter, the risk of getting an error is very high. So that's why we're importing the entire customtkinter folder to the exe. And I use `onedir` because it's a lot faster than `onefile`. If you insist, you can just change the command to onefile. The only problem is that it'll be slower.

Also, make sure to import the `blue.json` file. Pyinstaller doesn't import that file automatically thus resulting in an error when we try to open the compiled exe file.

## Alternate method

Well, there's an alternate method to compile an .py to .exe. It still uses pyinstaller but it does has a GUI, making the job easier. The app is called **Auto Py to Exe**. To install:

` pip install auto-py-to-exe`

To open the app, type `auto-py-to-exe` in the terminal. A new GUI Window should get opened. Now, you can select every file by exploring the File manager and compile at the end. For more info about Auto Py to Exe, chech this link: https://pypi.org/project/auto-py-to-exe/