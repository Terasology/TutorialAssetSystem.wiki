TODO: Separate page in multiple pages.

Small tutorial about asset usage.
Prerequisites: You should have your workspace ready with Terasology in Eclipse oder IntelliJ and be ready to launch gradle commands on the project.
This tutorial will be written from an eclipse perspective but should be easy to follow with IntelliJ though.

# Setup the module
Lets create a new module to get started. For your own experiments you can select a different name.
Launch the following command on the Terasology project:
```
gradlew createModuleTutorialAssets
```
This will create a new module ```TutorialAssets``` in the ```Terasology/modules``` directory.
For Eclipse now run
```
gradlew eclipse
```
to generate the required project files.

Now from the eclipse workspace, select ```File -> Import -> Existing Projects into Workspace```. Select the Terasology directory as root directory and make sure the checkbox ```Search for nested projects``` is checked (good practice to import multiple modules anyway). Select the created module and import it.
The module should appear as new project in the workspace.


# Add a new block to the game
Let's add a simple block first:
* It should be solid
* It should have a simple texture (how about an "information"-I?)
* It should be hard to destroy as gaining new information may be tough ;)

## About block definitions
Block data can be defined on four locations, all inside the ```assets``` folder:

1. ```blocks``` contains the block definitions. All files in this folder should have a ```.block``` extension.

    Block definitions are limited to a number of properties. See [https://github.com/MovingBlocks/Terasology/wiki/Block-architecture](https://github.com/MovingBlocks/Terasology/wiki/Block-architecture) for a complete list.

2. ```blockTiles``` contains the block tile textures. This should be ```.png``` files with a size of 16x16.

3. ```shapes``` contains special shapes for blocks with a unique model. Files in this foulder should have a ```.shape``` extension. See [https://github.com/MovingBlocks/Terasology/wiki/Shape-Architecture](https://github.com/MovingBlocks/Terasology/wiki/Shape-Architecture) for a full reference on how to generate this files from blender.

4. ```prefabs``` contains additional definitions for a block. Files in this folder should have a ```.prefab``` extension. Everything which can not be defined in the ```.block```-file should be defined here. In most of the cases, this will be Components and their initial values. Thank about a spike component, which defines how many damage you will take if you touch a cactus block.

By naming conventions, all files for one block must have the same name. So for our cactus block, we would define ```blocks/cactus.block```, ```blockTiles/cactus.png```, ```shapes/catus.shape```, ```prefabs/cactus.prefab```

## Let's define our block
1. The block will be named ```information```. We start with the texture first.
    Place the ```information.png``` inside the ```blockTiles``` folder.

    [[images/information.png]]

2. Now we define the actual block in a new file ```blocks/information.block``` with the following content:
    ```
    {
        "displayName": "Information",
        "categories" : ["information"],
        "hardness": 42    
    }
    ```
    The definition only requires non-default values, so we will be fine with this. For example our ```information.png```-Texture will be picked automatically for us, based on the filename. Omit the category for now, this will define the material type which is required later in the tutorial.

We omit the shape and prefab part here, so we are ready to test our block ingame.
Launch the game, create a new game and don't forget to enable the module before starting :)

Ingame open the console and execute the ```giveBlock information``` command.
If other information blocks are present, the full command for exact this block is ```giveBlock TutorialAssets:Information```

If everything works as expected, the block is ready to be used ingame.

[[images/screen1.png]]

# Add a new item to the game
We now have our information block, now let's add a tool for this block:
* It should work like the other items known from the inventory (icon, equipable, ...)
* It should have a cool icon, why not use some glasses to retrieve the information?
* It should help us to get our information really fast ;)
Ok, we have a new block, let's add a tool to work with the block.
Items are defined as prefabs and are commonly based on the ```engine:iconItem``` or a subtype of it.
In case of programming, this is like an extension. You may want to have a look at the engine prefabs ```iconItem.prefab``` and ```itemBase.prefab``` to see what is defined by default.

## Short info about a texture atlas
A texture atlas is a larger texture, which is split by a given grid in smaller icons.
As the name says, textures are defined at ```assets/textures``` with the ```.png``` extension and an atlas is defined at ```assets/atlas``` as textfile with ```.atlas``` extension.

## Short info about damage types
Items can do different kinds of damage. Imagine a hammer doing blunt damage which is great for smashing rocks while a scissor does sharp damage to get your tiny flowers in good shape.

Damage types are defined as prefabs, some of them are predefind in the engine at ```assets/prefabs/damageTypes```
Most interesting for us is the ```materialDamageMultiplier``` from ```BlockDamageModifierComponent``` which increases the items block damage for a given material.


## Let's add our icon
We need only one icon for our glasses, there are 3 spaces left in the atlas texture for your own experiments:

[[images/tutorialTools.png]]

1. Add the image to ```assets/textures/tutorialTools.png```.

2. Now we will create an atlas, to tell the game where the icon is located:
    
    Create a new file for the atlas at ```assets/atlas/tutorialTools.atlas``` with the following content:
    ```
    {
        "texture" : "TutorialAssets:tutorialTools",
        "textureSize" : [32, 32],
        "grid" : {
            "tileSize" : [16, 16],
            "gridDimensions" : [2, 2],
            "tileNames" : [
                "theGlasses", "", "", ""
            ]
        }
        }

    ```
    As you can see, we defined an atlas for a 32x32 texture, with a size of 16x16 for each icon and an overall dimension of 2x2 tiles. The first tile 
    - texture points to our png file
    - textureSize defines the overall size of the atlas texture
    - grid defines the size of each tile and the dimensions of the entire atlas
    - tileNames is a list of the icons. As our atlas contains only one item, we have only the glasses :)

3. Now bring it all together and define the prefab for the item:

    Create a new file at ```assets/prefabs/theGlasses.prefab" with the following content:
    ```
    {
        "parent" : "engine:iconItem",
        "DisplayName" : {
            "name" : "The Glasses"
        },
        "Item" : {
            "icon" : "TutorialAssets:tutorialTools#theGlasses",
            "damageType" : "TutorialAssets:glassesDamage"
        }
    }
    ```
    - parent is the parent prefab. The ```engine:iconItem``` defines most of the stuff required for a default item.
    - DisplayName should be self explanatory
    - The icon defines the icon from our atlas. The path reads as: Search in the ```TutorialAssets``` module for an atlas named ```tutorialTools``` and use the icon with the name ```theGlasses".
    - The damageType is a damagetype, we will define now in a new file at ```assets/prefabs/damageTypes/glassesDamage.prefab``` with the following content:
    ```
    {
        "parent" : "engine:physicalDamage",
        "blockDamageModifier" : {
            "materialDamageMultiplier" : {"information" : 21}
        }
    }
    ```
    - We used the physicalDamage from the engine as default, as it is the common one for tools.
    - The damage modifier refers to the material category from our block definition. Our glasses should do 21 times the damage of a pickaxe on our information block.

You can now give yourself your glasses ingame using ```giveItem theGlasses```. If you placed the information block using the steps from above, you should be able to smash it super fast with your brand new glasses ;)

[[images/screen2.png]]