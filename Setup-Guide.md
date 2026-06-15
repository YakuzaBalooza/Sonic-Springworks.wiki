# Sonic Springworks Setup Guide

This guide will walk you through installing Unreal Engine 5 and setting up Sonic Springworks.

## Unreal Engine 5.4.4
_This guide assumes you’ll use the Epic Games Launcher to manage installations of Unreal Engine.  
<n/>For instructions on building the editor from source, please see the [official Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/building-unreal-engine-from-source)_

Download the [Epic Games Launcher](https://store.epicgames.com/en-US/download) and sign-in to your account (or create one if you have not already).  
<img width="800" height="294" alt="SetupUe0" src="https://github.com/user-attachments/assets/e83fc121-a6a4-4565-976a-5c3e3a88107e" />

Once you are signed-in on the Epic Games Launcher...  
    1. Click on the Unreal Engine tab on the left.  
    2. Click on the Library tab at the top.  
    3. Click on the yellow + button, to the right of “Engine Versions”.  
<img width="791" height="309" alt="SetupUe1" src="https://github.com/user-attachments/assets/27b572cf-72f5-460a-83a7-9cd31c86c705" />

A grey box will now appear. Click on the dropdown (next to the version number) and select “5.4.4”.  
<img width="676" height="460" alt="SetupUe2" src="https://github.com/user-attachments/assets/9748dacf-7033-432a-b0ec-c4fc1c5d9d08" />  
_Note that these images will show 5.6.0 since 5.4.4 is already installed here. You should still use 5.4.4._  

After agreeing to the User Terms, you will be prompted with options regarding where the engine will be installed and more.  
You are fine to leave the file paths at their default.  
<img width="471" height="240" alt="SetupUe3" src="https://github.com/user-attachments/assets/e0a998fb-d515-46d8-a87d-b561ae6a58bf" />  

You may also, in the Options button, install/uninstall different content from the engine.  
You are also fine to leave these be if you wish.  
<img width="422" height="360" alt="SetupUe4" src="https://github.com/user-attachments/assets/87b59685-5df3-4424-8ed4-3c6d3c2984c4" />  
_I personally uninstall the Templates, etc. to save on disk space, as I don’t use those content packages._  

When you are ready, click the Install button to install Unreal Engine 5.4.4 to your system.  

Once UE5.4.4 is installed, you may move on to the next step (NinjaCharacter).


## Project Files
There are a few ways to download the project files. This guide will cover three methods. 
* Downloading from Releases  
* Downloading from Main  
* Forking and Cloning with GitHub Desktop  

_**Only one method should be used to download the project files. You do not have to do multiple.**_

### Downloading from Releases
Navigate to the Releases tab (on the right of the main repository screen).  
<img width="780" height="297" alt="SetupReleases" src="https://github.com/user-attachments/assets/5dc4fe19-e249-4ea4-a2e2-78b76f2f9765" />

Then, go to the specific revision you wish to use and download the ZIP file attached to that revision.  
<img width="594" height="360" alt="SetupReleases1" src="https://github.com/user-attachments/assets/a67f9778-fe03-4743-b8e2-0f16c25e2efa" />  

Extract the contents of the downloaded ZIP file to the directory you wish to keep your project in.  
EX: `C:\Users\(your name)\Documents\Unreal Projects`  

### Downloading from Main
1. Go to the Code tab.  
2. Click the green "<> Code" button.  
3. Click on "Download ZIP".  
<img width="865" height="332" alt="SetupProj0" src="https://github.com/user-attachments/assets/56448892-1f91-48a1-b928-04f6c93e4152" />

Extract the contents of the downloaded ZIP file to the directory you wish to keep your project in.  
EX: `C:\Users\(your name)\Documents\Unreal Projects`  

### Forking and Cloning with GitHub Desktop
GitHub Desktop is a useful tool for version control, letting you backtrack to previous edits in the event that something breaks.  

To begin, though, we need to clone the Sonic Springworks repository.  
This means we'll be making a "copy" of the repository onto our own account so we may do whatever with it.

First, make sure you are signed-in to GitHub on your web browser (or create an account if you have not already).  

Then, go to the main page for the Sonic Springworks repository and click the Fork button.  
<img width="862" height="255" alt="SetupFork" src="https://github.com/user-attachments/assets/41e7dec3-4fa5-4cd5-a543-cc162a2ea45e" />  

You should now see this screen.  
<img width="938" height="623" alt="SetupFork1" src="https://github.com/user-attachments/assets/d50deeaa-d2dc-4099-844f-c9d5177fddd7" />  
* Ensure you are selected as the Owner of this Fork.  
* You may change the name and description of the Fork if you wish, such as to suit your own project.  
* Leave "Copy the main branch only" checked.  
Click the green "Create fork" button and you should now have a fork of the main repository.  


With that done, you may now [download GitHub Desktop](https://desktop.github.com/download/).  
Once downloaded, sign-in to your GitHub account.  

Once signed-in, go to File>Clone Repository in the top left of GitHub Desktop.
<img width="441" height="320" alt="SetupFork2" src="https://github.com/user-attachments/assets/b933ce8e-f57b-4b86-b423-cffc4c9df7a6" />  

You'll now be prompted to select a repository and the path to clone said repository to.  
* Search for the name of your fork.  
* Select your fork.  
* Browse and select the directory you wish to keep your project in.  

Once you've selected your fork and the place to clone to, click the blue "Clone" button to put your fork onto your device.  
Now you'll be able to work on your project and push the files to your fork for safe keeping.  

For more information about using GitHub Desktop, see [the official website](https://github.com/apps/desktop).


## NinjaCharacter (v1.0, v1.0.1 ONLY)
If you downloaded Sonic Springworks' project files from the main branch or release v1.1 or later, you may skip this section.
  
If you downloaded Sonic Springworks' via release v1.0 or v1.0.1, then you will need to set up the NinjaCharacter plugin in UE5.4.4's installation folder.
This plugin is necessary for Sonic Springworks to function.  

Download the plugin from [this link](https://drive.google.com/file/d/1St-45WxbFPU5jzhmYtO9-3pvc5cmHRzd/view?usp=sharing).

Once downloaded, extract the contents of the ZIP to the following location.  
`C:\Program Files\Epic Games\UE_5.4\Engine\Plugins`  
Alternatively, you may extract the contents of the ZIP, then copy them to this path.  

When copied, the Plugins folder should look something like this.  
<img width="313" height="275" alt="SetupNinja0" src="https://github.com/user-attachments/assets/6b67900a-4777-43c3-b442-1e8d706abb7c" />  

No further action is needed. Sonic Springworks should now correctly launch.