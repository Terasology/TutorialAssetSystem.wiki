## Setup
1. Refer to [this](https://github.com/Terasology/TutorialAssetSystem/wiki/Installing-Blender-Add-on) guide on how to install the Blender Add-on.
2. The directory can be selected using the ![directory](https://user-images.githubusercontent.com/14962635/29182627-3c00d802-7e1d-11e7-94c7-e5a0f8590a96.JPG) button. This directory can be the asset directory of the game where the files can be exported directly. An existing module directory can be selected and the files are exported there.
3. The directory can also be selected using the ![module](https://user-images.githubusercontent.com/14962635/29183776-8883c1c2-7e21-11e7-8c9b-4f43fdc7f630.jpg) button to export the module. Further details are provided below.  
4. As an example the [skeleton model](https://github.com/MetaTerasology/GooeysQuests/tree/master/skeleton) can be used to follow along for this tutorial. It contains model, texture and animations for the skeleton.  

> The directory path can be saved by navigating to File->User Preferences->Save User Settings.  

## Exporting Model  

1. The model created in Blender can be exported for Terasology in .md5mesh format.
2. The mesh will be exported in the directory specified in a folder called **skeletalMesh**.  

3. Click **Export <modelName>.md5mesh** to export the mesh.  

![export_model](https://user-images.githubusercontent.com/14962635/29182662-5c4b4eb2-7e1d-11e7-8cd3-f2eba5b18322.JPG)

> Make sure the model has UV laid out otherwise the script will throw an error.

## Exporting the Animations

> Make sure all the actions are created under a new scene and the scene has the same name as that of action.  

![action_scene](https://user-images.githubusercontent.com/14962635/29183061-e4d1fb2c-7e1e-11e7-98b8-7d5810558c60.JPG)
***
1. Animations are exported in a **.md5anim** format.
1. List of animations to be exported can be selected in the UI. The animations that are selected will be exported to a folder called **animations** inside the directory that is selected.
2. After selecting the animations click the **Export Selected Animations** button to export the animations to the directory.  

![animationexport](https://user-images.githubusercontent.com/14962635/29183204-6a9aab50-7e1f-11e7-8c24-5afc1f314f68.JPG)

## Exporting Prefab  

The prefab is exported inside a folder called **prefabs** in the directory that is selected.
The prefab is created from a template file. Actions present in the blender file are added to the prefab file according to their name.
* Action name containing **stand** or **idle** in their name are put under the **Stand** "animation Pool".
* Action name containing **walk** in their name are put under **Walk** "animation Pool".
* Action name containing **die** in their name are put under **Die** "animation Pool".
* All other actions are put under **Stand** "animation Pool".

## Exporting Texture  

> The texture must be present in the directory of the folder of **.blend** file. named **modelNameTexture.png**.

The texture is exported inside a folder called **textures** in the directory that is selected.

## Exporting Module inside a folder

The entire module can be exported using the ![module](https://user-images.githubusercontent.com/14962635/29183776-8883c1c2-7e21-11e7-8c9b-4f43fdc7f630.jpg) button in the Panel.  
After the export the default directory path becomes the one where the module was exported. This facilitates in exporting modified content for the same module.

![moduleexport](https://user-images.githubusercontent.com/14962635/29184031-77c2e934-7e22-11e7-993c-c7915f330bc1.JPG)

## Exporting Module (.jar) for use in Terasology  

1. Navigate to File->Export->**Export zip for Terasology**.
2. Select the directory to export and click **Export Zip**.  

![exportjar](https://user-images.githubusercontent.com/14962635/29184814-24e61bca-7e25-11e7-95d4-f7dca0331e41.jpg)
The file exported is a ready to use module file. It can be copied into the modules folder(or better created there) and can be activated in game.
> The command **spawnPrefab modelName** can be used to spawn an entity.