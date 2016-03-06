Let's add a simple block first:
* It should be solid
* It should have a simple texture (how about an "information"-I?)
* It should be hard to destroy as gaining new information may be tough ;)

To understand which file defines which aspect of a block and where to put all these files please have a look at the [[Block Definition|Block Definition]] page.

### Let's define our block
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