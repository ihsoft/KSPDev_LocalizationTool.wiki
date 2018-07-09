When translating a mod, the translator usually face the following problems:
1. It's not clear where the string is presented. Without understanding the context, the translation may become awkward or even incorrect.
2. It's hard to understand if the localized string will look nice in the game.

Both of the problems are usually solved via a trial and error approach. However, it may consume a lot of time. The game cannot pick-up the changed `.cfg` file from the disk, so a game restart is required even for a small change. The localization tool solves both of the problems!

Before going further make sure you're familiar with the tool's [UI basics](UI-basics).

# Understanding which string is shown where

A properly programmed mod, which follows the [KSPDev localization concept](https://github.com/ihsoft/KSPDev/wiki/Add-localization-support-with-KSPDev-Utils), has already provided a description for every string that needs localization. However, it may not be enough to figure out the right place in the game GUI. In many cases you may resolve it by using the stock game feature, and request showing the localization tags instead of the real strings (the dialog is activated by `Alt+F12`):

![Request showing tags](../raw/master/WikiImages/ShowLocalizationTags.png)

However, it doesn't always help. The trick is, many game GUI features do cache the strings. You may discover that in spite of enabling the right mode, many of the strings are still not updated. Specifically, it affects the part descriptions in the editor: some strings get updated but many strings don't.

![Partially updated tag strings](../raw/master/WikiImages/PartiallyUpdatedStrings.png)

The tool can help here via its "update strings" ability. Just press the _"Update all the parts in the game DB"_ button once you've changed the game's debug mode, and most of the strings will be updated:

![Partially updated tag strings](../raw/master/WikiImages/UpdateGameDbAction.png)

This command updates literally _every part_ in the game, including the associated language files. Depending on the number of the parts and on the game system performance, it may take from several seconds up to several minutes. During the update the game will be hanging, so stay patient. After it's done, the part will look like this:

![Partially updated tag strings](../raw/master/WikiImages/AllUpdatedStrings.png)

_Note_, that some strings still can be not updated. Those are cached by the modules that don't handle the language changed event. Nothing can be done here, except the game reloading.

# Making the strings to fit the game GUI

It's very usual that a string is shown in the specific GUI place, where there is not much space to draw the text. A too long string may break the game UI. A too short string may be insufficient to give enough information to the player. To get it fixed you may want to try different versions of the translation, and see it "in place". Normally, you'd need to restart the game on every string update, but the tool allows you avoiding it. Update the strings in the localization file (the `.cfg` one), save it, and ask the tool to do the update. For this, select the localization content you're being updated:

![Reload localization strings action](../raw/master/WikiImages/ReloadStringsAction.png)

In the example above only the localization file will be updated. The assemblies may notice it, but the part descriptions will not get updated. To have them updated either do a full DB update (see above), or select the parts together with the localization resource:

![Reload strings in the parts](../raw/master/WikiImages/ReloadStringsActionWithParts.png)

In this case the selected parts will be forcibly updated with the new strings.