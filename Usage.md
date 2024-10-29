## Introduction
- This page provide a detailed walk through on how to use the experimental features I expand from Evelyn's build of `hd2-audio-modder`. I will explain through an example of making three variants of SFX mods for Adjudicator.
- The experimental features mainly try to improve the workflow of audio modding by automating manual works and integrating all the existing label into `hd2-audio-modder` itself.
- You can still use this version of `hd2-audio-modder` like the way you use Evelyn's build of `hd2-audio-modder`. 
- As the name "experimental" suggested, this build of `hd2-audio-modder` will be less stable since it's not battle-tested by multiple users. Bugs will appear but most of them will be related to user interface.
## Installation & Running the Executable
- To use this version of `hd2-audio-modder`, please go to the release page download `hd2-audio-modder`.
  - Windows
  - Linux
- Unzip the archive at a location where you have a convenience access. Please avoid moving the following content since they are crucial to the normal operation of the executable.
  - `vgmstream-win64` folder (`vgmstream-linux` if you're on Linux)
  - `hd2_audio_db.db` file
  - `AudioConversionTemplate` folder
  - `theme` folder
  - `azure.tcl` file
- Locate the executable (`audio_modder.exe` on Windows, `audio_modder` on Linux) and run it.
- If this is your first time using `hd2-audio-modder`, a window that similar to File Explorer will show up, and ask you to locate your Helldivers 2 game data folder. This process should only happen once, which is at initial install.
- If you don't know where your Helldivers 2 game data folder locates at,
  - Open your Steam client, click on "Library" tab to go to "Library" page
  - Locate and select Helldivers 2 from all games you have, displayed in the left menu
  - Right click on the entry you selected, click on "Properties" in the pop up menu
  - Click on "Installed Files"
  - Click on "Browse", this will open up File Explorer at the location of Helldivers 2 game directory in your PC 
    - For example, `D:\Program Files\Steam\steamapps\common\Helldivers 2`

![image](https://github.com/user-attachments/assets/b85cf317-e1f5-42aa-a87f-77d614b69439)

- After locating your Helldivers 2 game data folder, click on "Select Folder". This will serve as a reference place for the modding tool to locate vanilla game archives.
- Now, you should see the main user interface of `hd2-audio-modder`.

![image](https://github.com/user-attachments/assets/3e0f6de9-5293-4cde-8ac2-1758d2bbad7f)

## Example Walk Through (Modding SFXs of Adjudicator)
- Here's an example walk through on how to use experimental features to automate and formalize your workflow.
- Specifically, I will be making three variants of SFX mods for Adjudicator.
  - AKM from Insurgency Sandstorm
  - G3A3 from Insurgency Sandstorm
  - Mk14 from Insurgency Sandstorm
- There's also a folder called `Example` after you unzip the release zip file. This folder contains all the audio sources and finalized specification file (`spec.json`) used in this example.

![image](https://github.com/user-attachments/assets/e416c1a9-a4bd-47a5-b7c7-b7bbf519f742)

### Step 1: Locate and Open Game Archive
- First, we need to locate and open the game archive for Adjudicator. There are two ways to do it. I will explain both.
#### Option 1
- Hover mouse cursor onto "File" tab. Under "File" tab, go to "Open". Inside of "Open", click on "From HD2 Data Folder".

![image](https://github.com/user-attachments/assets/f484d170-4d70-40b3-84d3-16aa56f3ed4c)

- A window that similar to "File Explorer" will show up. This is the game data folder of Helldivers 2 in your PC.
- The game archive that is associated Adjudicator is `a66d7cf238070ca7`. If you're working with other audio archives, please refer [this spreadsheet](https://docs.google.com/spreadsheets/d/1oQys_OI5DWou4GeRE3mW56j7BIi4M7KftBIPAl1ULFw/edit?gid=828891450#gid=828891450) for more information.

![image](https://github.com/user-attachments/assets/17642ddf-9f7b-48c1-af45-6a60da9e599a)

- Select the one **without** an file extension, and click on "Open" to load the archive.
#### Option 2
- You can directly search for the vanilla game archive in the archive search bar. You can either enter keywords or the full game archive ID (In this case, `a66d7cf238070ca7`). 
  - As you enter more keywords, a list of suggestions will show up at the bottom. 
  - Use arrow key up and down navigate different suggestions.

![image](https://github.com/user-attachments/assets/cebcb237-852e-4a50-8758-0a4fef056863)

- In our example, there's only one suggestion result that matches up what we want. Hit "Enter" to load the game archive.
### Step 2: Navigating and Exploring Audio Sources
- Once the game archive is loaded, you should see the following

![image](https://github.com/user-attachments/assets/5c8d5c15-7bc6-468d-8dd6-c953f158bd63)

- In the middle of tree view, click the arrow to expand and show all audio sources that are associated with Adjudicator.

![image](https://github.com/user-attachments/assets/42cf0d47-16ce-4849-aa2a-d0a61b1b88c6)

- There are number of audio sources that are associated with Adjudicator. Each audio source has an unique number ID associated with it.
- Since I have modded Adjudicator before, there are four audio sources that are related to main body (the loud and punchy part) of the sound when Adjudicator is firing.
- The four audio sources we need to change have the following IDs attached to them:
  - `872092613`
  - `947154282`
  - `81887028`
  - `101340640`
- Instead of scrolling through the list of audio sources, you can use the search bar on the top right to locate a specific audio source.
- Paste in `872092613` in the search bar, and hit enter. This should highlight the first audio source (There's only one) whose ID matches the search query.

![image](https://github.com/user-attachments/assets/cffee60f-39cb-481a-8de8-5ce39b39999b)

- The next three audio sources are come right after each other under `872092613`. We don't need to search for the next three.
- You can click on one of the audio source (Let say `872092613`) to play its audio. 
- You can also use arrow key (up and down) to navigate the list of audio sources when you're focus in the tree view that sits on the middle. Click anywhere on the tree view to focus it. Hit "Enter" to play the audio of the current blue highlighted audio source.
### Step 3: Labelling
- If you're modding a game archive that you haven't modded before, you will need to go through the list of audio sources to figure out what each audio source is correspond to.
- These four audio sources we located at Step 2 will be randomly selected among four, and play when you fire the Adjudicator. There's no guarantee which will be selected so we need to changes all four of them.
- Instead of keep tracking the unique IDs of these four audio sources we located Step 2, let give them human-readable names instead. They will be useful in the later part of this tutorial.
  - For `872092613`, let name it `transient_01`
  - For `947154282`, let name it `transient_02`
  - For `81887028`, let name it `transient_03`
  - For `101340640`, let name it `transient_04`
- If you're wondering why I name them with `transient`, you can quickly take a look on [this guide](https://youtu.be/_J56n496u6k?si=NhbVkJl4tFlf8mGD&t=186) on how to make gun SFX.
- This is my workflow on labelling and transcribing different audio source, specifically working with weapons and stratagems. If you have a workflow that fit you better, feel free to change it, or leave a message if the current user interface cannot achieve and I will take a look on how to improve the implementation of the user interface.
### Step 4: Preparing and Organizing Your Own Audio Sources
- In this step, I will be using the audio sources that comes with installation. I will mod G3A3 SFX into Adjudicator first.
- The audio sources for G3A3 are in the `Example/G3A3` folder. I already name and organize them in the following manner before releasing the installation:

![image](https://github.com/user-attachments/assets/f4b34305-6029-42f6-b76d-d91a6a3ff478)

- As you can see, the naming of each of my audio source match up the labels we made at Step 3. Keep this in mind as well as the directory path in this image (`C:\Users\Dekr0\Desktop\experimental-0.0.0\Example\G3A3`) when you're moving into Step 5.
### Step 5: Writing Specification File
- We will write a specification file to tell the audio modding tool how to import my four audio sources in directory `C:\Users\Dekr0\Desktop\experimental-0.0.0\Example\G3A3` shown at Step 4, and patch them into the four vanilla audio sources we located at Step 3.
- Let's create a new specification file called `adjudicator.json` in the folder `Example`.

![image](https://github.com/user-attachments/assets/5063f07f-8e79-4849-8ce5-34c78f7f4763)

- A specification file will starts with a opening curly bracket `{` and ends with a closing curly bracket `}`.
- Inside the opening curly bracket and closing curly bracket, it must starts with a key-value pair of `"v": 2,`.
```json
{
    "v": 2,
}
```
- In the next line, it must have this key-value pair of `"specs": []`
```json
{
    "v": 2,
    "specs": []
}
```
- Inside of the pair of square bracket `[]` for field `specs`, we will add the following
```json
{
    "workspace": "C:\\Users\\Dekr0\\Desktop\\experimental-0.0.0\\Example\\G3A3",
    "mapping": {
        "transient_01": "872092613",
        "transient_02": "947154282",
        "transient_03": "81887028",
        "transient_04": "101340640"
    }
}
```
- The above essentially tells the audio modding tool to locate the directory path specified by field `workspace` (In this case, `C:\Users\Dekr0\Desktop\experimental-0.0.0\Example\G3A3`).
  - The double backslashes is a syntax requirement for JSON format files. Make sure to append an extra backslash whenever there's a single backslash in the path.
- After the audio modding tool locate the directory path in field `workspace`, it then reads a list of key-value pairs in field `mapping`.
- For each key-value pair, the audio modding will look for a `.wav` file with the name specified by the key, inside the directory path specified by `workspace`. Then, it will import and patch it into an audio source with the unique ID specified by the value into the Adjudicator game archive.
- Here full explanations to clear out the confusion.
  1. The audio modding tool will look for `transient_01.wav` in directory `C:\Users\Dekr0\Desktop\experimental-0.0.0\Example\G3A3`, and will import and patch it into audio source with unique ID `872092613` in the Adjudicator game archive.
  2. The audio modding tool will look for `transient_02.wav` in directory `C:\Users\Dekr0\Desktop\experimental-0.0.0\Example\G3A3`, and will import and patch it into audio source with unique ID `947154282` in the Adjudicator game archive.
  3. The audio modding tool will look for `transient_03.wav` in directory `C:\Users\Dekr0\Desktop\experimental-0.0.0\Example\G3A33`, and will import and patch it into audio source with unique ID `81887028` in the Adjudicator game archive.
  4. The audio modding tool will look for `transient_04.wav` in directory `C:\Users\Dekr0\Desktop\experimental-0.0.0\Example\G3A3`, and will import and patch it into audio source with unique ID `101340640` in the Adjudicator game archive.
- At this point, our specification file should look like the following:
```json
{
    "v": 2,
    "specs": [
        {
            "workspace": "C:\\Users\\Dekr0\\Desktop\\experimental-0.0.0\\Example\\G3A3",
            "mapping": {
                "transient_01": "872092613",
                "transient_02": "947154282",
                "transient_03": "81887028",
                "transient_04": "101340640"
            }
        }
    ]
}
```
- Lastly, we can add the following **optional** field `write_patch_to`. The value of this field can be a path anywhere in your PC. This field tells the audio modding tool to immediately generate a patch to the specified destination, right after patching all my audio source into the corresponding vanilla audio source in the current opened game archive (In this case, the Adjudicator game archive).
```json
{
    "v": 2,
    "specs": [
        {
            "workspace": "C:\\Users\\Dekr0\\Desktop\\experimental-0.0.0\\Example\\G3A3",
            "mapping": {
                "transient_01": "872092613",
                "transient_02": "947154282",
                "transient_03": "81887028",
                "transient_04": "101340640"
            },
            "write_patch_to": "D:\\Program Files\\Steam\\steamapps\\common\\Helldivers 2\\data"
        }
    ]
}
```
- Here, I specify to generate a patch in the Helldivers 2 game data directory.
- Alternatively you can replace with field `workspace` with `G3A3`. This is the same as "C:\\Users\\Dekr0\\Desktop\\experimental-0.0.0\\Example\\G3A3" since the audio modding tool use the path of `adjudicator.json` as a reference path to look for folder `G3A3`.
  - This rule is same to field `write_patch_to`.
- At this point, your `adjudicator.json` specification file should look like this.

![image](https://github.com/user-attachments/assets/bb980c1e-a0da-4f8c-9476-2b750e118ae4)

### Step 6: Importing Using Specification File
- In the audio modding tool, make sure that the audio modding tool still has the Adjudicator game archive loaded. 
- Hover mouse cursor on the "File" tab. Under "File" tab, go to "Import". Inside "Import", click on "From spec.json (.wav)"
- It will show up "File Explorer" to ask you select a given specification file to import your audio sources into the currently opened game archive (In this case, the Adjudicator game archive).

![image](https://github.com/user-attachments/assets/49cbab08-a7b9-4544-984a-074689858acd)

- Locate the specification file you have written and save at Step 5. Once you locate it, click on "Open" to start the import process.

![image](https://github.com/user-attachments/assets/c246dd81-d454-483f-8af4-9382b5f1126a)

- If everything goes smoothly, you should see four audio sources in the tree view highlighted with white colour. That indicates there are changes happen to those audio sources. 

![image](https://github.com/user-attachments/assets/dfd789eb-b905-4a2b-aafc-53dbff9ffbe3)

- Play that four white highlighted audio sources to confirm the results.
- Go to your Helldivers 2 game data folder. Confirm that a new patch with name `a66d7cf238070ca7.patch_0` is also generated.

![image](https://github.com/user-attachments/assets/2bd78c3a-dd1c-4268-ae3d-c2f848440712)

- Before move onto Step 7, open Helldivers 2 and test the patch result of Adjudicator in game.
### Step 7: Reuse
- You might see where the direction of this step is going to be. Currently, we only make one single variant of SFX for Adjudicator using G3A3 from Insurgency Sandstorm. We still have to two more to go.
- Since we already have our labelling and specification file prepare, we can reuse them whenever we want to use different external audio sources, as long as you use the same filename for your external audio sources as your labels do.
- So, I have my other audio sources for AKM and MK14 prepared and organized in the following manner:

![image](https://github.com/user-attachments/assets/4d8dd97c-d23b-4240-9ae2-5768754237b1)

- They're exactly identical to the one as we're modding G3A3 SFX to the Adjudicator.
- Now, we can reuse our specification file with some copy & paste and some minor tweaks on the `write_patch_to` and `workspace` fields. Here's our specification file looks like after modification.
```json
{
    "v": 2,
    "specs": [
        {
            "workspace": "D:\\HD2_SFX\\hd2-sfx-project\\adj\\demo\\G3A3",
            "mapping": {
                "transient_01": "872092613",
                "transient_02": "947154282",
                "transient_03": "81887028",
                "transient_04": "101340640"
            },
            "write_patch_to": "D:\\HD2_SFX\\hd2-sfx-project\\adj\\demo\\G3A3"
        },
	{
            "workspace": "D:\\HD2_SFX\\hd2-sfx-project\\adj\\demo\\AKM",
            "mapping": {
                "transient_01": "872092613",
                "transient_02": "947154282",
                "transient_03": "81887028",
                "transient_04": "101340640"
            },
            "write_patch_to": "D:\\HD2_SFX\\hd2-sfx-project\\adj\\demo\\AKM"
        },
	{
            "workspace": "D:\\HD2_SFX\\hd2-sfx-project\\adj\\demo\\MK14",
            "mapping": {
                "transient_01": "872092613",
                "transient_02": "947154282",
                "transient_03": "81887028",
                "transient_04": "101340640"
            },
            "write_patch_to": "D:\\HD2_SFX\\hd2-sfx-project\\adj\\demo\\MK14"
        }
    ]
}
```
- Since my audio sources for AKM and MK14 are in different directories, I need to change the workspace so the audio modding tool can locate them.
- Also, I change the `write_patch_to` field for each variant of SFX mod for Adjudicator to prevent overwriting each other when generating each respective patch at the same place.
- Now, you can repeat the same process at Step 6. If you done every correctly, you should see there are three patches, each of them is at different destination.

![image](https://github.com/user-attachments/assets/8386ae15-797c-4c93-a7d5-5bb43f8a171a)