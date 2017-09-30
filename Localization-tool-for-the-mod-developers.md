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

[[https://github.com/ihsoft/KSPDev_LocalizationTool/blob/master/WikiImages/ExportPartStringsAction.png|alt=Extract part strings screen]]
[[../blob/master/WikiImages/ExportPartStringsAction.png|alt=Extract part strings screen]]
[[../raw/master/WikiImages/ExportPartStringsAction.png|alt=Extract part strings screen]]
[[../../raw/master/WikiImages/ExportPartStringsAction.png|alt=Extract part strings screen]]

![test1](../raw/master/WikiImages/ExportPartStringsAction.png)
![test3](../../raw/master/WikiImages/ExportPartStringsAction.png)

The exported config file will be stored in the folder:
```
Kerbal Space Program/GameData/KSPDev/LocalizationTool/PluginData/Lang
```
The exact name of the exported file depends on the selection. The tool tries to give a meaningful name. If there was one assembly selected as well, then the exported file name will be prefixed with this assembly name. Otherwise, it will be just `settings.cfg`.

Usually, the parts and the assemblies strings are stored in the same file. So for the best result select the parts together with the assemblies that contains the related parts modules.

_NOTE_. If there was an existing file with the same name, it will be silently overwritten.

The language settings in the file will match the current game language settings. E.g. if the current game locale is set to `ru`, then the resulted file will have this locale setup:
```
Localization
{
  ru
  {
    // strings....
  }
}
```

When making an initial language file, the default locale is usually expected to be `en-us`. So you may need to adjust the file.

# Make the localized parts

The localized part configs refer the tags instead of the real strings. It's expected that the tags are mentioned in the localization file for the selected game locale. The game introduces an informal format of how the localization tags should be referred. E.g.
```
PART
{
  title = #KIS_beer_Part_title //#KIS_beer_Part_title = Bub's Beer
}
```

The comment to the right of the localized string gives the context. The tool recognizes this format and, when detected, uses the default string from the comment when no localized content was found for the tag. Also, the tool will export the configs following this format.

![Export part configs action](https://i.imgur.com/maJDE1C.png)

The resulted configs will be saved into the folder:
```
Kerbal Space Program/GameData/KSPDev/LocalizationTool/PluginData/Parts
```

Each file will be named after its part. And the content of the file will be modified so that the localizable fields are referring the tag, instead of the the actual text. E.g. if the source part config was:
```
PART
{
  title = Bub's Beer
}
```
Then the exported result will be:
```
PART
{
  title = #KIS_beer_Part_title // #KIS_beer_Part_title = Bub's Beer
}
```

The tool generates the tag name basing on the part and the field names. The following fields are get localized:
* The part's title: _title_.
* The part's description: _description_.
* The part's manufacturer name: _manufacturer_.
* The part's tags: _tags_. Be careful modifying this localization. The game won't understand the _tags_ value if it's partially localized. E.g. `tags = tag1 tag2 #myLoctag`.

# Extract strings from the assemblies

The tool can always find and extract the GUI strings for the part events, actions and user visible fields. In case of the assembly is fully supporting the [KSPDev localization concept](https://github.com/ihsoft/KSPDev/wiki/Add-localization-support-with-KSPDev-Utils), _all_ the GUI strings can be extracted.

In order to export these strings, just select the assemblies in the content window. Often, there is a set of parts that are provided by the same mod. In this case it makes sense to select the related parts as well to have all the strings to be stored in the same file (see [Extracting strings from the part configs](#extracting-strings-from-the-part-configs)).

![Export strings from the assemblies](https://i.imgur.com/490AdKu.png)

In case of the assembly doesn't provide any part modules, it may not be shown by default in the content window. try selecting the "Show assemblies with no modules" to reveal the system libraries. Be ready to see the unrelated stuff in this case.

The resulted localization file is stored in the same way as it happens for the part strings.

Remember, that you can export the strings for the parts and the assembly(-ies) at the same time:

![Export part and assembly strings](https://i.imgur.com/sHKBPqN.png)

In this case all the strings will be saved in just one file, and it will be named after the selected assembly.