### Integration and Making of a 3DSE Sound Item - the hard modded way

The integration is a little easier than for an AudioClip, but making the contents is harder.

We still need the AssetBundleManifest for loading our list file. We use the one we already created in the first part. And for this reason we can also use our list file and simply add new lists to it. 
1. In this example the 3DSE group (ID 11) and the original 環境音 category (ID 40) is extended with a new sound item. So in 00.unity3d you would select ItemList_00_11_40 and mark it for copying:

![image](https://user-images.githubusercontent.com/1881060/101062635-2d832980-3592-11eb-9e64-30d8dbe50379.png) 

When we mark a source asset for copying it gets underlined. 

![image](https://user-images.githubusercontent.com/1881060/101062970-9074c080-3592-11eb-842e-9c940bd3c402.png) 

Into our list file we paste the marked asset. Now it is named as our original 