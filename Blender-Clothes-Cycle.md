State of this document: unfinished, but nearly done.

We begin the cycle with an import from Sb3UGS. I had exported the original long KK gloves, and imported the FBX in Blender 2.90.1.

![KK_Clothes_Cycle 1](https://user-images.githubusercontent.com/1881060/96248995-c93de380-0fac-11eb-914f-6b21cf5bfe37.png) 

The skinned mesh shows some **translation** and it has lost its original **Parent Bone**. For fixing the parent bone we need to set the Armature's rotation from 90 to 0. 

![KK_Clothes_Cycle 2](https://user-images.githubusercontent.com/1881060/96249000-cba03d80-0fac-11eb-94bb-60383b2104fa.png) 

Now everything lies flat on the floor. Make the future mesh parent the only active bone, add select the mesh. Make sure that you are in Object Mode when you set the Parent Bone. 

![KK_Clothes_Cycle 3](https://user-images.githubusercontent.com/1881060/96249006-cd6a0100-0fac-11eb-9eee-0dcbda1275d7.png) 

Great, now revert the Armature's rotation back to 90. Next **Apply** the mesh's translation. 

![KK_Clothes_Cycle 4](https://user-images.githubusercontent.com/1881060/96249008-cf33c480-0fac-11eb-9be5-1d633681c0ee.png) 

Even better, the mesh looks like shortly after import, but it is now corrected and allows to be exported. The FBX exporter does it right here.

In Unity editor we create an AssetBundle file for the gloves: 

In your project folder is an Assets/Editor folder e.g. ...\KKModdingTools\Assets\Editor. The following script will never be executed from the game, it is for Unity editor itself and removes unused bones from the imported meshes: [BlenderFBX_Postprocessor.cs](https://github.com/enimaroah/3D-Misc/blob/master/Unity/BlenderFBX_Postprocessor.cs). 
1. Select the FBX file. I had put it into ...\KKModdingTools\Assets\Mods. Change the import options. Dont forget to **Apply**. 

![KK_Clothes_Cycle 7](https://user-images.githubusercontent.com/1881060/96249100-f7bbbe80-0fac-11eb-8733-4168631a9288.png) 

2. Drag the FBX file somewhere into the scene. Expand it there to reach p_o_gloves_long. Set the Layer to CHARA, confirm that you want that for childs as well, add a ChaClothesComponent MB in which you register the SkinnedMeshRenderer in rendNormal. 

3. Drag p_o_gloves_long down to create a prefab and assign an AssetBundle filename. 

![KK_Clothes_Cycle 8](https://user-images.githubusercontent.com/1881060/96249103-f9858200-0fac-11eb-9585-f532a2fa72fe.png) 

Then build the AssetBundle, or zipmod and test it in game. 

![KK_Clothes_Cycle 9](https://user-images.githubusercontent.com/1881060/96249110-fbe7dc00-0fac-11eb-9260-473586a9cdb3.png)

Inspecting the AssetBundle has some surprises for us. 
![KK_Clothes_Cycle 10](https://user-images.githubusercontent.com/1881060/96248915-a9a6bb00-0fac-11eb-95ea-ca9da3dc9750.png)

1. The bounding box of the mesh greatly differs from the original. That is because of the Bind Poses - Bone Matrices in Sb3UGS. They are a remainder of Blender's FBX importer when the local coordinates were transformed for breaking free from the Bone Parent or from Blender's "Apply" of the translation. For that reason Sb3UGS shows unmatching Bind Poses in the tooltip. This means that the mesh in not in "Rest Pose", and computing the rest pose in that state would shift the mesh in an unwanted way. If we would want to revert that in Sb3UGS, we would use the FBX exported from Blender using "WorldCoordinate" option and additionally we would have to compute the "Rest Pose" after replacement.

2. The number of Bone Hashes is still very high and not aligned with Bones / Bind Pose. Luckly, Unity doesn't use them. Their hash values are computed for the original hierarchy beginning with Armature which is not longer inside the prefab.