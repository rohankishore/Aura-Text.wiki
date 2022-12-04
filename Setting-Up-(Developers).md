# Setting Up For Devs and Contributors

Hi. First of all, thanks for contributing / showing interest to contribute to Aura Notes. People like you help to keep this project alive and running. I guess you're here because of some doubt and you need help. Well, you're at the right place!

## Setting Up

Download the code or clone the repo. Run the ```main.py``` file.

## Required Libraries

- Customtkinter ```pip install customtkinter``` ```Modified Tkinter for UI```
- Pyttsx3 ```pip install pyttsx3```  ```Text to Speech```
- Pyperclip ```pip install pyperclip```  ```For Copying a string```
- Pillow ```pip install pillow```  ```Image Manipulation```
- Googletrans ```pip install googletrans```  ```Translation```
- Wikipedia ```pip install wikipedia```  ```Get articles from Wikipedia```

### Pre-installed Libs
- Tkinter  ```UI```
- Idlelib `Syntax Highlighting`
- Webbrowser `Browser Control`
- datetime `Get Current date and time`
- re `Requests info from the web`
- random `chooses random elements from a data type`

## External Files Needed And its uses

The `main.py` is divided into multiple .py files to reduce the number of lines, the space of .exe etc. These files are:
- ModuleFile.py
- SearchMod.py
- Translate.py

The `ModuleFile.py` Includes most of the features for the main app. This includes the settings page, themes, syntax highlighting, Wikipedia etc. This file has the most number of functions.

The `SearchMod.py` includes the 'Search In' functions. This file consists of the function code for Search in Youtube, Google, etc

The `Translate.py` includes the functions required for the Translate feature. This includes Translate selection, complete note translation, and quick translation.