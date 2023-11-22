This is intended as an in-depth guide for new translation contributors. It covers the entire process of editing existing translations, creating new ones, forking the repository, and submitting a pull request to get your contribution included in the project.

For more information on translation config syntax & how localization support works, see the documentation for [radj307.Localization](https://github.com/radj307/Localization).

# Localization.Editor (WIP)

You can use the [Localization.Editor](https://github.com/radj307/Localization.Editor) application to edit & create translation configs with a GUI instead of editing the files in a text editor.  
It is still in early development. Feedback is appreciated, and can be submitted on the issues page of that repository.


# Getting Started

This is the easiest way for a beginner to get started.

 1. Log in to Github and navigate to the [Volume Control](https://github.com/radj307/volume-control) repository in your browser.
 2. Click the **Fork** button.  
    ![](https://i.imgur.com/1bFwA6V.png)  
    The following page will open. Select your Github account under the **Owner** dropdown box, then click **Create Fork**.
    ![](https://i.imgur.com/Uk7VjTB.png)  
 3. After a short wait, your forked repository should load.  
    
    If it doesn't open automatically, you can find your fork at this URL:  
    `https://github.com/<YOUR_GITHUB_USERNAME>/volume-control`  
 4. When you have your fork of the repo open in your browser, press the period key (`.`/`>`) to open Github's browser-based version of VS Code *(referred to from here on as the "editor")*.
 5. Take note of the locations of the `VolumeControl/Localization` & `VolumeControl.HotkeyActions/Localization` directories.  
    ![](https://i.imgur.com/xHXpDVB.png)

Before you start writing anything, you should know a bit about how Volume Control's translation configs are structured. Skim through the next section to learn more.

# File Format

| Directory                                  | Description                                   |
|--------------------------------------------|-----------------------------------------------|
| `VolumeControl/Localization`               | Translations for the main application.        |
| `VolumeControl.HotkeyActions/Localization` | Translations for the built-in hotkey actions. |

Translation configs are JSON *(or YAML)* files that contain the translated strings for a language. Don't worry if you aren't familiar with JSON files, you don't actually need to know anything about them to follow this guide.  

**User-Created Addons** can also define translations. This is discussed in more detail [in the addon development guide](https://radj307.github.io/volume-control/html/md_docs__addon_development.html).


## File Naming Conventions

**Application Translation Configs** must be named `<LOCALE_ID>.loc.json`, where `<LOCALE_ID>` is the 2-character [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) of the language defined within that file. You're probably already familiar with the locale ID of your language as you've probably seen it in other places before.  
If you're unsure, or just double-checking, you can find the code associated with your language under the **`639-1`** column of [this table on wikipedia](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).  

For example, the locale ID of English is `en`, so the `en.loc.json` file contains translations for the English language.

**Hotkey Action Translation Configs** must be named `<LOCALE_ID>-HotkeyActions.loc.json`, where `<LOCALE_ID>` is the same 2-character language code as the one discussed above. This naming convention also applies to translation configs in third-party addons, except `HotkeyActions` is replaced with the name of the addon assembly.


## Translation Keys

A *key* is a string associated with a *value*. In the following example, `MainWindow` is a key, and `Hello World!` is a value.
```json
"MainWindow": "Hello World!"
```
Values can be either strings like `"Hello World!"`, or containers with subkeys like in the following example:
```json
"MainWindow": {
  "Text1": "Hello"
  "Text2": "World!"
}
```
Multiple keys are combined to specify which string to get from a translation config. For example, the value of `MainWindow.Text1` is `Hello`, while the value of `MainWindow.Text2` is `World!`.  
When Volume Control requests a translated string, it expects a key with a specific (English) name. The value is what determines the actual text that is displayed.  
***Do not change the names of keys or Volume Control will not be able to find them!***

## Translation Config Syntax

*Syntax* refers to a certain expected pattern of words, symbols, and/or phrases. Volume Control supports 2 different syntaxes in JSON & YAML translation configs:
- Single-Language
- Multi-Language

**Single-Language** syntax supports 1 language per file, where the language name is determined by the `$LanguageName` special key. The following example defines a language named `English (US/CA)` with a single translated string, `Hello World!`, with the key `MainWindow.Text`.
```json
{
  "$LanguageName": "English (US/CA)",
  "MainWindow": {
    "Text": "Hello World!"
  }
}
```
**Multi-Language** syntax is more verbose and can support any number of languages in the same file. The following example is equivalent to the previous one:
```json
{
  "MainWindow": {
    "Text": {
      "English (US/CA)": "Hello World!"
    }
  }
}
```
When using multi-language syntax, special care must be taken to ensure that all of the language name keys are identical. Incorrectly-spelled keys will be interpreted as separate languages.

> ### ⚠️ Note
> If you choose to use multi-language syntax, **do not define multiple languages in the same file!** This is to make maintenance easier if something ever needs to be changed in the future.


# Debugging Translations

Volume Control can write warning messages to the log when a translation is requested, but couldn't be found for the current language.  
To enable this feature, open [`VolumeControl.json`](https://github.com/radj307/volume-control/wiki/Where-are-the-Config-&-Log-Files%3F) in a text editor and change the following line:  
```json
  "LogMissingTranslations": true,
```
Messages will appear when a translation is displayed in the UI, so if you're debugging a translation that appears on the **Settings** tab, switch to the Settings tab to trigger the log message. Here's an example of some missing translation log messages:
```
23:49:38:000  [WARN]      [LocalizationHelper] "English (US/CA)" is missing a translation for key "VolumeControl.ListNotification.Options.FadeIn.Tooltip"
23:49:38:001  [WARN]      [LocalizationHelper] "English (US/CA)" is missing a translation for key "VolumeControl.ListNotification.Options.FadeOut.Tooltip"
                                                ^^^^^^^^^^^^^^^                                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                                 Language Name                                                   Missing Translation Key
```
Not all missing translations are a cause for concern, however. The English translation deliberately leaves out some translations for things like certain tooltips & keyboard key names when the additional information isn't needed by English-speaking users. These are available for other languages that may require more context, or have very long words that can interfere with the application's appearance.

## Testing Translation Configs

If you want to test a translation config prior to submitting it in a PR, you can have Volume Control load it by editing the config file.  
1. Create a directory to store WIP translation configs, and copy the path *(to the directory, **not** the file(s) in the directory)*.
2. Add the path to `LocalizationDirectories` in [`VolumeControl.json`](https://github.com/radj307/volume-control/wiki/Where-are-the-Config-&-Log-Files%3F):
   ```json
     "LocalizationDirectories": [
       "X:/Directory/Path"
     ],
   ```
3. Start Volume Control.  
   Once a directory has been added to `LocalizationDirectories`, you don't need to restart VC after making changes to translation configs in that directory. Instead, just click on the **Reload** button under **Settings** -> **Language**.

*Note:* If you're testing a translation config for a language that is already built in to Volume Control, your custom translation config will be merged with the existing one & overwrite any keys that were already present.


# How to Edit an Existing Translation

Open the translation config file *(found in `VolumeControl/Localization`)* associated with the translation you want to modify, then proceed to [Add a Missing Translated String](#add-a-missing-translated-string) or [Change an Existing Translated String](#change-an-existing-translated-string).  
Removing a translated string is fairly self-explanatory; simply delete the sections you want to remove from your translation config file.

## Add a Missing Translated String

 1. Copy the missing section(s) from `en.loc.json` and paste it into the correct position(s) in your translation config file.
 2. Change `English (US/CA)` to your language name using the find & replace tool *(CTRL+F ➔ Click on the arrow icon)*.
 3. Replace the English string(s) with the translated string(s).

## Change an Existing Translated String

 1. Find the string you want to change. *(CTRL+F)*
 2. Replace the string with the new translated string.

# How to Create a New Translation

There are 3 main steps to creating a new translation. Each step is described in detail below.  
 1. [Create a new translation config for the main application.](#step-1-create-a-new-translation-config-for-the-main-application)
 2. [Create a new translation config for the default hotkey actions.](#step-2-create-a-new-translation-config-for-the-default-hotkey-actions)
 3. [Mark the new files as embedded resources.](#step-3-mark-the-new-files-as-embedded-resources)

#### Step 1: Create a new translation config for the main application.

In this step, you'll be translating strings used throughout the application.

 1. Create a new file in the `VolumeControl/Localization` directory *(R+Click ➔ New File)*.  
    Make sure you follow the [File Naming Conventions](#file-naming-conventions) for **Application Translation Configs**!
 2. Copy the contents of the `en.loc.json` file into the new file.
 3. Using the find & replace tool *(CTRL+F ➔ Click on the arrow icon)*,
    search for `English (US/CA)` and replace it with the name of your language.
 4. Go through each english string and replace it with the equivalent string in your language.  
    > Make sure you preserve special characters such as newlines (`\n`), tabs (`\t`), and macros (`${ID}`), or the translated string will not appear correctly.  
    > Some entries also make strategic use of spaces to align text across different lines, for example:  
    > `"Are you sure you want to delete hotkey ${ID}?\n\n- 'Yes'     Delete the hotkey.\n- 'No'      Do not delete the hotkey.\n- 'Cancel'  Don't show this again. (Press again to delete)\n"`  
    > When changing these entries, be sure to use the correct number of spaces to preserve the alignment!  
    >
    > Some translation strings are not provided in the English translation config because they aren't necessary:  
    > ![image](https://github.com/radj307/volume-control/assets/1927798/d3d47235-401c-4a28-a174-22390da3c775)  
    > If you see an empty section, you can add a translation string to it if your language needs additional context for something:  
    > ![image](https://github.com/radj307/volume-control/assets/1927798/6cdb4061-4aee-4441-88a6-fa85e3d86aa0)



#### Step 2: Create a new translation config for the default hotkey actions.

In this step, you'll be translating strings used by the default hotkey actions.

 1. Create a new file in the `VolumeControl.HotkeyActions/Localization` directory *(R+Click ➔ New File)*.  
    Make sure you follow the [File Naming Conventions](#file-naming-conventions) for **Hotkey Action Translation Configs**!
 2. Copy the contents of the `en-HotkeyActions.loc.json` file into the new file.
 3. Using the find & replace tool *(CTRL+F ➔ Click on the arrow icon)*,
    search for `English (US/CA)` and replace it with the name of your language.
 4. Go through each english string and replace it with the equivalent string in your language.  
    > Again, make sure you preserve special characters such as newlines (`\n`), tabs (`\t`), and macros (`${ID}`), or the translated string will not appear correctly.

#### Step 3: Mark the new files as embedded resources.

This is the last step in creating a new translation, and it is also the easiest. You need to add 4 lines in 2 different files.

 1. Open `VolumeControl/VolumeControl.csproj`:  
    ![image-showing-where-VolumeControl.csproj-is](https://github.com/radj307/volume-control/assets/1927798/69525664-5536-4031-bcac-8e9aa14c28e7)
 2. Scroll down to find an `<ItemGroup>` element with a long list of entries that look like `<None Remove="..." />`.   
    > Add a new line at ***Line #1*** in the below image, and type the name of your new translation config file:  
    > `<None Remove="Localization\<LOCALE_ID>.loc.json" />`  
    > Add a new line at ***Line #2*** in the below image, and type the name of your new translation config file again:  
    > `<EmbeddedResource Include="Localization\<LOCALE_ID>.loc.json" />`  
    > ![image-showing-where-line1-and-line2-are-in-VolumeControl.csproj](https://github.com/radj307/volume-control/assets/1927798/b404b855-5114-4483-9fef-e160e092fce1)
 3. Save and close `VolumeControl/VolumeControl.csproj`.
 4. Open `VolumeControl.HotkeyActions/VolumeControl.HotkeyActions.csproj`:  
    ![image-showing-where-VolumeControl.HotkeyActions.csproj-is](https://github.com/radj307/volume-control/assets/1927798/31e2f328-520a-4e2e-82a7-f6a99d4ff63e)
 5. Again, scroll down to find an `<ItemGroup>` element with a list of entries that look like `<None Remove="..." />`  
    > Add a new line at ***Line #1*** in the below image, and type the name of your new translation config file:  
    > `<None Remove="Localization\<LOCALE_ID>-HotkeyActions.loc.json" />`  
    > Add a new line at ***Line #2*** in the below image, and type the name of your new translation config file again:  
    > `<EmbeddedResource Include="Localization\<LOCALE_ID>-HotkeyActions.loc.json" />`  
    > ![image-showing-where-line1-and-line2-are-in-VolumeControl.HotkeyActions.csproj](https://github.com/radj307/volume-control/assets/1927798/a2cf5978-8059-4305-a32e-28f539887955)
 6. Save and close `VolumeControl.HotkeyActions/VolumeControl.HotkeyActions.csproj`.  

You've successfully created a new translation and embedded it in the application!  
All that's left now is to push your changes and submit a pull request.


# Push Your Changes

Changes that you make in the editor will not appear in your forked repository until you **push** them.  

 1. Switch to the **SOURCE CONTROL** tab in the editor.
 2. Enter a brief description of the changes you've made in the **Message** field, such as *"Added support for X language"* or *"Changed `Some.Path` to `SomeString`"*. This description is relative to whichever file(s) you've edited/created, so keep it brief and don't worry about context.
 3. Click **Commit & Push** or press **CTRL+ENTER** to push your changes.

Your forked repository will now contain your changes, and you're ready to submit a pull request.

# Submit a Pull Request

Pull Requests (PRs) are Github's way of pushing changes across forked repositories. By submitting a pull request, you can contribute to Volume Control directly, and your Github username and picture *(if you have one)* will appear in the **Contributors** section of the main repository:  
![image](https://github.com/radj307/volume-control/assets/1927798/fe81f315-bc01-44ea-8c00-8fcfb5fa6682)


 1. Open https://github.com/radj307/volume-control/pulls in your browser of choice.
 2. Click **New pull request**.  
    ![](https://i.imgur.com/VVGlFEt.png)
 3. Click **compare across forks**.  
    ![](https://i.imgur.com/L3jLiSD.png)
 4. Change the **base repository** dropdown box to your fork, then click **Create pull request**.  
    ![](https://i.imgur.com/N71GFoS.png)
 5. Give your PR a name and fill in any relevant information in the description field, then click **Create pull request**.

You're all done! The developers will review your pull request and merge the changes if everything looks good, otherwise they will ask you to make changes first. For more information, see [Updating a Pull Request](#updating-a-pull-request).

## Updating a Pull Request

If the developers ask you to make changes to your pull request before merging it into the main repository, ***Don't close your existing pull request!***  
All you have to do to update your existing pull request is [push more changes](#pushing-your-changes). Your pull request will automatically be updated and no further action is required.  
