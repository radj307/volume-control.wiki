This is intended as an in-depth guide for new translation contributors. It covers the entire process of editing existing translations, creating new ones, forking the repository, and submitting a pull request to get your contribution included in the project.

For more information on the C# library that Volume Control uses to implement localization support, see the documentation for [CodingSeb.Localization](https://github.com/codingseb/Localization).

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

# File Format

| Directory                                  | Description                                   | File Naming Convention               |
|--------------------------------------------|-----------------------------------------------|--------------------------------------|
| `VolumeControl/Localization`               | Translations for the main application.        | `<LOCALE_ID>.loc.json`               |
| `VolumeControl.HotkeyActions/Localization` | Translations for the built-in hotkey actions. | `<LOCALE_ID>-HotkeyActions.loc.json` |

Translation configs are in JSON format. Don't worry if you aren't familiar with JSON files, you don't need to know anything about them to provide translations if you follow this guide.  

Each translation config file should contain translated strings for exactly **ONE** (1) language. Don't define multiple languages in the same file!

**User-Created Addons** can also define translations. This is discussed in more detail [in the addon development guide](https://radj307.github.io/volume-control/html/md_docs__addon_development.html).

## File Naming Conventions

**Application Translation Configs** must be named `<LOCALE_ID>.loc.json`, where `<LOCALE_ID>` is the 2-character [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) of the language defined within that file. You're probably already familiar with the locale ID of your language as you've probably seen it in other places before.  
If you're unsure, or just double-checking, you can find the code associated with your language under the **`639-1`** column of [this table on wikipedia](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).  

For example, the locale ID of English is `en`, so the `en.loc.json` file contains translations for the English language.

**Hotkey Action Translation Configs** must be named `<LOCALE_ID>-HotkeyActions.loc.json`, where `<LOCALE_ID>` is the same 2-character language code as the one discussed above. This naming convention also applies to translation configs in third-party addons.


## String "Paths"

Each translated [string](https://en.wikipedia.org/wiki/String_(computer_science)) used by Volume Control is accessed via a **PATH** that corresponds to the structure of the translation config file. These paths are named and organized in such a way as to *(loosely)* represent the underlying XAML code that defines the structure of the window.  
**These path names MUST be in English and cannot be changed!**

For example, the path `VolumeControl.MainWindow.CaptionBar.Title.Content` refers to the window title:  
![](https://i.imgur.com/w05XhDN.png)  
and appears in the translation config as a series of nested JSON objects with a JSON string value in it:  
![](https://i.imgur.com/nl4rV6L.png)  

Translated strings are provided as JSON string values in the format `"<LANGUAGE_NAME>": "<STRING>"`, where `<STRING>` is the translated string and `<LANGUAGE_NAME>` is the language name shown in the settings tab:  
![](https://i.imgur.com/3IzCcNv.png)  

> Language names **MUST** be consistent throughout the entire file! Any translated strings defined with a typo in the language name will be interpreted as a seperate language.  
> For this reason, it is **HIGHLY** recommended to use the Find & Replace feature *(CTRL+F ➔ Click on the arrow icon)* instead of typing the name every time:  
> ![](https://i.imgur.com/ySNkurc.png)

If you follow the instructions in this guide, you won't need to worry about the actual structure of the translation config file beyond ensuring it matches the structure of `en.loc.json`.  

# Edit an Existing Translation

Open the translation config file *(found in `VolumeControl/Localization`)* associated with the translation you want to modify, then proceed to [Add a Missing Translated String](#add-a-missing-translated-string) or [Change an Existing Translated String](#change-an-existing-translated-string).  
Removing a translated string is fairly self-explanatory; simply delete the sections you want to remove from your translation config file.

## Add a Missing Translated String

 1. Copy the missing section(s) from `en.loc.json` and paste it into the correct position(s) in your translation config file.
 2. Change `English (US/CA)` to your language name using the find & replace tool *(CTRL+F ➔ Click on the arrow icon)*.
 3. Replace the English string(s) with the translated string(s).

## Change an Existing Translated String

 1. Find the string you want to change. *(CTRL+F)*
 2. Replace the string with the new translated string.

# Create a New Translation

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
