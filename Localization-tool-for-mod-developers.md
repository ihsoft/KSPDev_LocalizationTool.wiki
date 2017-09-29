When a mod a needs to support the localization feature, the following typical steps are needed:
1. Extract the localizable strings from the part configs.
2. Update the part configs so that they use the localization tags instead of the hard coded strings.
3. Extract the strings used in the part’s context menu: events and fields. As well as the names of the part actions.
4. Update the C# code to use the tags for the names in events, actions and fields.
5. Extract the strings used in GUI.
6. Update the C# code to use the tags in the GUI rendering method(s).

The localization tool can automate steps #1, #2, and #3 for _any_ mod. If the mod is using the [KSPDev localization abilities](https://github.com/ihsoft/KSPDev/wiki/Add-localization-support-with-KSPDev-Utils), then the step #5 can also be automated, and the steps #4 and #6 are just not needed! I.e. in the best case scenario all the work is automated.

Before going further make sure you're familiar with the tool's [UI basics](UI-basics).

# Extracting strings from the part configs

Select the parts content and click the "Export strings" button:

![Extract part strings screen](https://i.imgur.com/pWeZxbP.png)

The exported config file will be stored in the folder:
```
Kerbal Space Program/GameData/KSPDev/LocalizationTool/PluginData
```
The exact name of the exported file depends on the selection. The tool tries to give a meaningful name. If there was one assembly selected as well, then the exported file name will be prefixed with this assembly name. Otherwise, it will be just `settings.cfg`.

Usually, the parts and the assemblies strings are stored in the same file. So for the best result select the parts together with the assemblies that contains the related parts modules.

_NOTE_. If there was an existing file with the same name, it will be silently overwritten.

