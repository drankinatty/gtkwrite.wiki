## Welcome to the Gtkwrite wiki!

The **Gtkwrite** editor is a project written in C using Gtk+2 that started as a quick small editor and has had bits added to it over time. It will compile as **gtkwrite** with **GtkSourceView** (for syntax highlighting, etc.) using the `make with=-DWGTKSOURCEVIEW2` define or it can be compiled as **gtkedit** without GtkSourceView (default) simply by issuing the `make` command. You should run `make clean` after each `git pull`. Packages are available for [OpenSuSE 13.1 through Leap 42.2](http://download.opensuse.org/repositories/home:/drankinatty/) and the current release and development branch builds are available for Archlinux in the AUR packages of [gtkwrite](https://aur.archlinux.org/packages/gtkwrite/) and [gtkwrite_git](https://aur.archlinux.org/packages/gtkwrite_git/), respectively. Builds successfully on Linux and Windows (see README.md for win32 build requirements)

All common features have associated keyboard shortcuts that are listed in each menu. The toolbar provides convenient access to the most common functionality. (the toolbar can be completely hidden `[Ctrl+T]` for those that like to work from the keyboard) Features include configurable font selection, syntax highlighting (with language selection adn styles provided by GtkSourceView), Smart home/end cursor positioning at softtab stops, Smart tab and backspace to softtab stops, Select all, Block Indent/Unindent to next softtab position or by an absolute number of characters, Incremental/global Find/Replace with options to search the whole buffer, from cursor, or within selection bounds. Find/Replace can be case sensitive/insensitive, whole-word only, and can be performed in the forward/backward direction. A Goto Line dialog provides quick access to any line in large files. The Goto dialog will search once and close if the `[Enter]` key is used, or remain open allowing multiple line navigation using the `[Keypad Enter]` (you can input the line or use a slider to relative positions in the file). 

A preferences dialog allows setting Appearance and Editing settings (tab/softtab settings, smart_backspace to softtab stops, word-wrap, smart home-end cursor movement, File Cleanup on save (remove trailing whitespace, require POSIX end-of-file, etc). Additional feature include Join-Lines, undo/redo and Line Numbers (with GtkSourceView), Saved File Reload, Insert File at Cursor, and all the standard Cut, Copy, Paste, Delete, etc..

There is always more to do and I'm sure there are some better ways to do them, but on balance the project code and source files are in fairly good shape and reasonably commented. Until time permits for further expansion here, I'll leave you with a few screenshots of the menu layout and the primary dialogs:


***

### Editor Screenshot

* ![Screenshot](https://www.rlfpllc.com/dl/gtkwrite/gtkedit_screenshot.png)
* [Screenshot (image link)](https://www.rlfpllc.com/dl/gtkwrite/gtkedit_screenshot.png)

### Menu/Toolbar

* ![Menu/Toolbar](https://www.rlfpllc.com/dl/gtkwrite/toolbar.png)
* [Menu/Toolbar (image link)](https://www.rlfpllc.com/dl/gtkwrite/toolbar.png)

### File Menu

* ![File Menu](https://www.rlfpllc.com/dl/gtkwrite/menu_file.png)
* [File Menu (image link)](https://www.rlfpllc.com/dl/gtkwrite/menu_file.png)

### Edit Menu

* ![Edit Menu](https://www.rlfpllc.com/dl/gtkwrite/menu_edit.png)
* [Edit Menu (image link)](https://www.rlfpllc.com/dl/gtkwrite/menu_edit.png)

### View Menu

* ![View Menu](https://www.rlfpllc.com/dl/gtkwrite/menu_view.png)
* [View Menu (image link)](https://www.rlfpllc.com/dl/gtkwrite/menu_view.png)

### Tools Menu

* ![Tools Menu](https://www.rlfpllc.com/dl/gtkwrite/menu_tools.png)
* [Tools Menu (image link)](https://www.rlfpllc.com/dl/gtkwrite/menu_tools.png)

### Find/Replace Dialog

* ![Find-Replace Dialog](https://www.rlfpllc.com/dl/gtkwrite/dlg_find_replace.png)
* [Find-Replace Dialog (image link)](https://www.rlfpllc.com/dl/gtkwrite/dlg_find_replace.png)

### Settings/Preferences

* ![Settings-Appearance](https://www.rlfpllc.com/dl/gtkwrite/settings_appearance.png)
* [Settings-Appearance (image link)](https://www.rlfpllc.com/dl/gtkwrite/settings_appearance.png)

* ![Settings-Editing](https://www.rlfpllc.com/dl/gtkwrite/settings_editing.png)
* [Settings-Editing (image link)](https://www.rlfpllc.com/dl/gtkwrite/settings_editing.png)

* ![Settings-Load/Save](https://www.rlfpllc.com/dl/gtkwrite/settings_filesave.png)
* [Settings-Load/Save (image link)](https://www.rlfpllc.com/dl/gtkwrite/settings_filesave.png)

(*note: if the images are not available, iptables is most likely to blame.. on my end, I've included links to the images as well.)

