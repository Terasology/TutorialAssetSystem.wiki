### This is a quick tutorial on how to export assets for the new glTF Pipeline.

## Getting started

You'll need to download [Blender](https://www.blender.org/) if you don't have it already, preferably a newer version (2.8 or higher) as those have the glTF exporter installed by default.

## Using Blender

After installing Blender, open the .blend file of the model you want to export, or otherwise, if the model is in another format such as FBX, OBJ, DAE, etc you should import it into Blender by clicking File -> Import -> Your model's format

![](https://i.imgur.com/7uoMaVs.png)

After you have your model inside Blender, remember to keep in mind that it can only one texture, be one mesh, and if it's rigged only have one root bone. You can join everything into one mesh by selecting all of the different meshes (Shift + Right click on each one, or A to select all) and then use Control + J to join.

## Exporting

Once we have everything set up, to export we just need to click on File -> Export -> glTF 2.0

![](https://i.imgur.com/4GQ4UCi.png)

And then after choosing the folder you want to export the model to, you need to change the format from .glb to .gltf on the bottom left menu


![](https://i.imgur.com/U436HNc.png)

Remember that glTF as well as .blend don't store texture files, so those need to be included separate.The glTF file should go into the _skeletalMesh _folder and the texture into the _textures _folder