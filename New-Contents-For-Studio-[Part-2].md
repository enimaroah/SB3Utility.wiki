### Integration and Making of a 3DSE Sound Item - the hard modded way

Such a 3DSE item is like other studio items but plays a sound with diminishing volume according to the distance of the camera. The integration is a little easier than for an AudioClip, but making the contents is harder.

We still need the AssetBundleManifest for loading our list file. We can use the one we already created in the [first part](https://github.com/enimaroah/SB3Utility/wiki/New-Contents-For-Studio-%5BPart-1%5D). And when we do we can also use our list file and simply add new lists to it. 
1. In this example the 3DSE group (ID 11) and the original 環境音 category (ID 40) is extended with a new sound item. So in 00.unity3d you would select ItemList_00_11_40 and mark it for copying: 
 
 ![image](https://user-images.githubusercontent.com/1881060/101062635-2d832980-3592-11eb-9e64-30d8dbe50379.png) 
 
 When we mark a source asset for copying it gets underlined. 
 
 ![image](https://user-images.githubusercontent.com/1881060/101062970-9074c080-3592-11eb-842e-9c940bd3c402.png) 
 
 We paste the marked asset into our list file. It should be renamed to ItemList_18_11_40 for the same reason as had been explained in the first part. The original items ended with ID 756. So our new item may look like this. 
 
 ![image](https://user-images.githubusercontent.com/1881060/101065981-1e05df80-3596-11eb-9bc3-e9e19da03730.png) 
 
 ![image](https://user-images.githubusercontent.com/1881060/101066407-a5ebe980-3596-11eb-8da3-d87f9b3a755e.png) 
 
2. Now the harder part for the contents file begins. 
 Open studio\00.unity3d, then open **p_koi_stu_3dse00_00** because it is such a 3DSE sound item and we need the MonoBehaviour[SEComponent] in the root from it. 

![image](https://user-images.githubusercontent.com/1881060/101070076-26ace480-359b-11eb-85a8-86cc9bb02bfa.png) 

 Where is our AudioClip here? Open that MonoBehaviour[SEComponent] with a double click. 
 
 ![image](https://user-images.githubusercontent.com/1881060/101072966-11d25000-359f-11eb-9c95-ba093804b789.png) 

 Alright, so we know that it is **khse_04**. We already know how to "Mark for Copying" which we use now for this AudioClip. Switch to the Snd tab of that file and do so. 

 Next open a placeholder file. Any AssetBundle file would be okay, preferably one without much contents like studio\38.unity. Use "Paste all Marked" to get the AudioClip into this file. Your selection window of marked assets may still include the list asset, uncheck it. 
 Then open an Animator in the placeholder file. 

 ![image](https://user-images.githubusercontent.com/1881060/101073785-3e3a9c00-35a0-11eb-80cf-1e4a1979f786.png) 
 
 Select the **MonoBehaviour[ItemComponent]** and delete it. See "Object Tree Help" at the bottom of the Object Tree for the shortcut. The MeshRenderer should be deleted likewise. 
 
 For copying the MonoBehaviour[SEComponent] you can either drag it over to the title of the target Animator and then further down onto the target Transform **o_koi_stu_bir03_01**, or you can undock that target editor first. Then the drag 'n drop is a little easier. For the latter drag the title of the target editor to another place. 

 ![image](https://user-images.githubusercontent.com/1881060/101071194-8d7ecd80-359c-11eb-8ea2-2dd3de6bc4eb.png) 

 You can double click on the editor title to dock it back where it came from. After deleting and drag 'n dropping the SEComponent MB the target Animator looks like this: 
 
 ![image](https://user-images.githubusercontent.com/1881060/101075842-d9347580-35a2-11eb-969d-2de281592cf3.png) 
  
 Great, prepare either your audio file or the AudioClip. Their names need to match when you "Replace ...". 
 
 ![image](https://user-images.githubusercontent.com/1881060/101074451-054ef700-35a1-11eb-82c2-14c17ff5f92a.png) 

 Finally "Save as..." into the folder and with the name you had used in the list entry. 
 
 ![image](https://user-images.githubusercontent.com/1881060/101074752-6971bb00-35a1-11eb-82bd-dda9a1d8e10c.png)