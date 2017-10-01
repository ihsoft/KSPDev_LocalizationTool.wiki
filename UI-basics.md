By default, the tool's UI is activated by the `Alt+F8` key combination (can be changed via the settings file). The dialog can only be seen in the main menu, the editor, and the flight scenes.

![Main screen](../raw/master/WikiImages/InitialScreen.png)

Most of the functionality is inactive until there is a content to work with. The Localization Tool finds the content by the path prefix within the game's `GameData`. You may search for the content by typing the prefix in the filter input box. You need at least 3 symbols to type to strate the search, and you may type as many symbols as you want up to the fill path to the interested resource. Note, that if you put the folder separator symbol in the prefix, it must be `/` even if you're on Windows.

Once the minimum filter is supplied, and there is a content found, it will be presented in the scroll box:

![Content found](../raw/master/WikiImages/ScreenWithPrifix.png)

The tool can recognize three types of the content:
* The part definitions (configs).
* The C# plug-in assemblies. By default only the assemblies that define the part modules are shown, but you may request to show any assembly found by selecting the "Show assemblies with no modules" option.
* The localization files for the _currently selected locale_ in the game. If the mod has multiple files for the different languages, the tool will only show one file that matches to the current game language.

In order to perform an action you need to select the content. Depending on the content selected, the different actions will become available:

![Content selected](../raw/master/WikiImages/ContentSelected.png)

It's very unlikely that you need all the functionality of the tool. Read [the manual](Home#what-to-read) to figure out what do you need and how to use the tool in that purpose.