# Volume Control Wiki

Welcome to the Volume Control wiki! This is mainly intended for users who want to build their own addons, but it may be helpful to others as well.

Simple, expandable hotkey application for Windows that adds customizable hotkeys mainly focused around controlling the volume of specific applications instead of the system volume.  

## Terminology
A brief list of terminology used throughout the program:

| Term     | Description                                                                                        ||
|----------|----------------------------------------------------------------------------------------------------|---|
| Device   | Audio devices, also known as *Audio Endpoints*. | ![image](https://user-images.githubusercontent.com/1927798/169676220-ce19fd69-a959-4142-9e85-62e0e46b1d20.png) |
| Session  | This is the audio session associated with a running process. These are visible in the audio mixer. | ![image](https://user-images.githubusercontent.com/1927798/169676229-0c23e402-b560-40cf-855e-44785e947c54.png) |

## Addon Development
Addons are written in C# with .NET Core 6 - you don't need any previous experience with C# in order to create addons, but this is not a tutorial for learning C#.  
You are legally allowed to create and redistribute addons so long as you comply with the terms of the [GPLv3](https://github.com/radj307/volume-control/blob/main/LICENSE) license - You must make the full source code available along with any redistributed binaries (`.dll`s in this case) without any terms or conditions.  

### Pre-Requisites
You'll need a copy of the Volume Control SDK, which is distributed through github actions.  
 1. On the [Actions](https://github.com/radj307/volume-control/actions) tab and find the most recent successful run of the 'Generate Release' action.
    ![image](https://user-images.githubusercontent.com/1927798/169680680-a3c318b6-0de1-4f0b-b5ce-f7f553103af1.png)  
    Click on the title: ![image](https://user-images.githubusercontent.com/1927798/169680696-895c2cc2-711b-47d8-a522-483a0fe30435.png)
 2. At the bottom of the page, click on the 'sdk' artifact to download it.  
    ![image](https://user-images.githubusercontent.com/1927798/169680760-13e79e2c-5161-4217-90c3-5bac5f5afc67.png)
 3. Extract the archive to a location of your choice; keep the filepath handy for later.  
    You should now have these files *(this may or may not be accurate in future versions)* located somewhere:  
    ![image](https://user-images.githubusercontent.com/1927798/169680790-d383dc96-983c-4b1d-94e5-a77507bda1a5.png)

### Environment Setup
This assumes you're using Visual Studio with the .NET/C# workload installed.  

When you see *italicized text* in this section, it means that the text can be swapped out for your own objects, names, or text.  

 1. Create a new .NET Core 6 Class Library type solution named *VolumeControl.TestAddon*.  
    ![image](https://user-images.githubusercontent.com/1927798/169677073-716d9c3b-5928-4414-8985-3dc22a79c160.png)  
    ![image](https://user-images.githubusercontent.com/1927798/169677083-622c7461-11bb-4b57-8eeb-664ced0fde6f.png)  
 2. In the solution explorer, expand the *VolumeControl.TestAddon* project and R+Click on the **Dependencies** entry, then select any of the **Add ... Reference** options.   
    ![image](https://user-images.githubusercontent.com/1927798/169680877-f5a0b8dc-153b-46bd-b566-3e25c6af01b4.png)
 3. Click on the **Browse** tab & add the DLLs from the sdk you downloaded earlier using the **Browse** button at the bottom.  
    ![image](https://user-images.githubusercontent.com/1927798/169681046-b9b1d092-8500-42d7-a587-3f75a5f3698c.png)  
    Once you're done, click **OK**.
 4. You are now able to create custom addons for Volume Control.  

Here's an example of an addon that adds a hotkey action named 'Custom Action' that writes a message to the log when triggered.  
```csharp
using System.ComponentModel;
using VolumeControl.API;
using VolumeControl.Hotkeys.Attributes;
using VolumeControl.Log;

namespace VolumeControl.TestAddon
{
    [ActionAddon(nameof(TestActionAddon))] //< This is required for all addon classes that should be loaded.
    public class TestActionAddon
    {
        // Here, we make a lambda that allows us to use `API` instead of `VCAPI.Default` every time we call it.
        //  `VCAPI` is a static global API exposed to all addons through the static VCAPI.Default property.
        private static VCAPI API => VCAPI.Default;

        // This is the global logging object, which can be accessed through the static VCAPI.Log property.
        //  Here, we do the same as above so we can write log messages with shorter syntax.
        private static LogWriter Log => VCAPI.Log;


        // Now let's create a hotkey action named 'CustomAction', using the action event handler signature.
        // All hotkey actions must return void, and accept 2 parameters of types object? & HandledEventArgs.
        [HotkeyAction] //< this is required for all hotkey action methods
        public void CustomAction(object? sender, HandledEventArgs e)
        {
            Log.Debug($"Successfully triggered addon method {nameof(CustomAction)}!",
                      $"Currently selected session name: '{API.AudioAPI.SelectedSession?.ProcessName}'");
        }
    }
}
```

