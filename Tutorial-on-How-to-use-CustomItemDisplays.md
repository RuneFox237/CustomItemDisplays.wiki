This Tutorial assumes you've already built a skin using KEB's skinbuilder and will start from the point at which you have a working skin.

**Note:**
**The Extension currently does not officially support modded items**

### Required Tools/Materials:
* [ItemDisplayPlacementHelper Mod](https://thunderstore.io/package/KingEnderBrine/ItemDisplayPlacementHelper/)
* [DebugToolkit Mod](https://thunderstore.io/package/IHarbHD/DebugToolkit/)
* A copy of your skin mod that already works in-game

### Importing the CustomItemDisplays Package
You'll need to import the package for this extension from github before you can use it.
To import packages into unity you'll need to open the Unity Package Manager.

On the Top Bar of Unity Navigate to Window->"Package Manager" A separate window should appear.

Hit the "+" in the top left of this window and select "Add package from Git URL".

Copy and paste the lines below into the field that appears separately and hit add after each one.

`https://github.com/RuneFox237/RoRSkinBuilderExtension.git`

`https://github.com/RuneFox237/CustomItemDisplays.git`

Unity will import the packages. There will likely be errors in the console upon importing the package. This is normal and we will go over how to fix them below.

Go to the top bar of Unity and open Edit->Project Settings. Navigate to Player->"Other Settings"->"Api Compatibility" and set it to ".NET 4.X". Exit out of that window when finished

![](https://i.imgur.com/mKQxODQ.png)
![](https://i.imgur.com/BFzMrJV.png)

Check the Console for Errors, if you hit clear and the only errors that show up are errors that look like the ones below then we are good to move on to the next step.

* Errors that state "Could not load signature of ___ due to: Could not load file or assembly ____"
* Errors that state "Unloading broken assembly ___, this assembly can cause crashes at runtime"

These errors are from KEB's skinbuilder and do not cause any issues. In my testing there has usually been around 5 of them.

### Setting up SkinBuilderExtension
CustomItemDisplays relies on the skin builder extension package that you installed alongside dynamic skins and we need to set it up. Create a new Game Object in the scene heiarchy and name it something like "Skin Builder Extension". Click "Add Component" and add the Skin Builder Extension to it.

Add a empty child to this Game Object and Name it something like "Custom Item Display". Add a Custom Item Display component to this game object.

Go back to the skin builder extension component and make sure you add the ModInfo to it. You can set the Mod Info field by either dragging them from the project window or clicking on the target next to the field and selecting them from the list that appears. Then add the the Custom Item Display to the extensions list. We will wait on hitting the build button until we've set up the Custom Items component

### Setting up Custom Items
Make sure you set the ModInfo in the Custom Item Display component.

In the skin list, add the skins you want to add custom item displays to. Each skin will have a list that you can add custom item displays to. If you don't add a custom item display, the skin will use the default item display for it's character.

Each Item Display has an Item Name and Display List.

*Item Name* - This is the 'internal name' if the item in RoR2. e.g. Lensmaker's Glasses are called CritGlasses internally.

To get this internal name you'll need to launch the game with the DebugToolkit mod installed. Once the game is done loading you can press ALT+CTRL+\` (the key next to 1 on the keyboard) to open the in-game developer console. If that button combination doesn't work, it's likely because you are using a non-QWERTY keyboard. Please consult the Modding Discord for the hotkey combo that would work for your specific keyboard.
Once you have the console open type `item_list` into the console and hit enter to print all the items in the item catalog. The name on the left is the internal name that you'll want to use for the Item Name while the name on the right should be the translated name.

<details>
<summary><b>Example Image of the item_list command</b></summary>

![image](https://user-images.githubusercontent.com/8129796/168455099-5d7eb2cb-da0c-4e85-8aa8-2aa856520ca0.png)

</details>

*Display List* - The display list is the list of all the instances of the display item that will appear on the character.

You can have multiple displays for the same item. If the original item had multiple displays with different models, custom item displays will iterate through the different models depending on which index the display was in.

<details>
<summary><b>Example of how multi object displays work</b></summary>

 1\. Base Item Display A

 2\. Base Item Display B

![]()

 1\. Custom Item Display A

 2\. Custom Item Display B

 3\. Custom Item Display A (Custom Item Display will loop around again to the original model and start again if more displays are added)

</details>

Each display in the display list can be input manually but it is faster to use KEB's [ItemDisplayPlacementHelper](https://thunderstore.io/package/KingEnderBrine/ItemDisplayPlacementHelper/) mod to generate them. Launch the game with that mod and a copy of your skin mod. Upon entering the main menu hit F2 to enter the helper scene. Please read the README for KEB's mod for instructions on how to use the mod.

When you have an item display set up the way you want, hit the settings button and change the copy format to **'parsing'** before hitting the 'copy IDR values' button.

Head to the item display and paste your copied values into the blank field above the 'update' button and hit 'update'. This should auto-fill the display values.

***TIP: I would suggest building the CustomItemDisplay extension with 1-2 items to start out and test to see if it's working without any errors before going forward with adding all the items you want to give custom displays***

When you are done adding all the custom item displays to the list you can hit the 'build' button on the component. Don't forget to also hit the 'build' button on the Skin Builder Extension component that we set up at the beginning of the tutorial.

### Common mistakes
* Make sure each item only has one instance in the list. i.e. you don't have multiple 'CritGlasses' instances in the list.
* Make sure the name of the item is spelled correctly/you have the right name
* Make sure you don't have any additional displays you aren't using in the Display list on any items or additional items in the Base Item Displays list
