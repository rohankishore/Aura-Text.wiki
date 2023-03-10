# Functions and their Uses

`AuraTextWidget`  :  Modified Tkinter Text widget with autocompletion. Used exclusively for Aura Text.

`Editor`  :  The main Class. Contains all the important code for UI and backend.

`get_matches`  :  Used only for autocompletion. Automatically searches and saves frequently used words and also pre-defined keywords.

`create_text_widget`  :  Creates the `AuraTextWidget` every time we open a new tab. 

`auto_indent`  :  Enables auto indents. Automatically inserts <Tab> for you.

`tab_pressed`  :  Changes the default Tkinter behaviour of inserting 8 spaces when clicking <Tab> to commonly used 4 spaces.

`finder`  :  Used only for Ctrl-F finder box. Contains the word search algo and also the UI for the textbox.

`redraw`  :  Re-renders line numbers everytime we click <Enter> or any keys to be specific. Helps to keep the line numbers accurate.

`right_speak`  :  Function for TTS. Reads aloud only mouse selection.

`full_speak`  :  Function for TTS. Reads aloud the full text file.

`time`  :  Inserts the current time in the active tab.