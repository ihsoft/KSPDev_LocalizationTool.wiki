When a mod a needs to support the localization feature, the following typical steps are needed:
1. Extract the localizable strings from the part configs.
2. Update the part configs so that they use the localization tags instead of the hard coded strings.
3. Extract the strings used in the part’s context menu: events and fields. As well as the names of the part actions.
4. Update the C# code to use the tags for the names in events, actions and fields.
5. Extract the strings used in GUI.
6. Update the C# code to use the tags in the GUI rendering method(s).

The localization tool can automate steps #1, #2, and #3 for _any_ mod. If the mod is using the [KSPDev localization abilities](https://github.com/ihsoft/KSPDev/wiki/Add-localization-support-with-KSPDev-Utils), then the step #5 can also be automated, and the steps #4 and #6 are just not needed! I.e. in the best case scenario all the work is automated.

__TBD__