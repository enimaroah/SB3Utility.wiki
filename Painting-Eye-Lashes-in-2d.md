Before doing this tutorial prepare your Gimp with the DDS plugin.

[1]: Open file bo_head_00.unity3d.  
[2]: Open Animator p_cf_head_00.  
[3]: Switch to the Mesh list, and select cf_O_face and cf_O_eyeline in that order.
   Select the first submesh of cf_O_eyeline.  
![EyeLashes01-meshes](https://user-images.githubusercontent.com/1881060/65986229-bfba0a00-e483-11e9-9e75-f8144c0afb47.png)  
[4]: Either switch to the Material list or click directly on cf_m_eyeline_00_up in "Materials used".  
![EyeLashes02-external_mat](https://user-images.githubusercontent.com/1881060/65986231-c052a080-e483-11e9-9f87-cc49bc6be191.png)  
[5]: The file bo_head_00.unity3d includes references to other files. But it uses CABinet names and not file names. There is a hint for such file names in the AssetBundle asset. Sb3UGS can dump this information into the Log window.  
![EyeLashes03a-assetbundle](https://user-images.githubusercontent.com/1881060/65986232-c052a080-e483-11e9-976e-8d6dda6e7aee.png) 
![EyeLashes03b-references](https://user-images.githubusercontent.com/1881060/65986233-c052a080-e483-11e9-8a6b-71b27faaeaa1.png)  
AssetBundle information and references may or may not have the same order. We need to try.  
[6]: Open the correct file. Then refresh the Material editor with a click on the Material again.  
![EyeLashes04-ext_tex](https://user-images.githubusercontent.com/1881060/65986234-c052a080-e483-11e9-9a6c-f3394d5c51fe.png)  
[7]: Select the texture from "Textures used" or Texture list.  
Select a colour for the UV map. Select uv map "0". Then click "Export".  
![EyeLashes05-tex_uvmap](https://user-images.githubusercontent.com/1881060/65986235-c052a080-e483-11e9-8cc9-638ab6a7d6f0.png)  
[8]: Drag an existing eyelashes texture into Gimp or create it in Gimp with the correct dimension.  
[9]: Then drag "UVs of cf_O_eyeline[0].png" into Gimp and check that it has its own layer.  
![EyeLashes06-Gimp](https://user-images.githubusercontent.com/1881060/65986237-c0eb3700-e483-11e9-850b-f5669c455f9f.png)  
[10]: Select your destination texture layer for paiting! Keep within the area marked by the uv map.  
![EyeLashes07-paint](https://user-images.githubusercontent.com/1881060/65986238-c0eb3700-e483-11e9-97dd-859db82762d3.png)  
[11]: Now we want to delete something from the destination texture. The colours can be painted over, but not the alpha channel. Have the destination texture selected in the Layer tab. Layer menu / Mask / Add Layer Mask... choose "White (full opacity)" then "Add". Paint it pitch black to remove!  
[12]: Switch off visibilty of the UV map. Then from the Image menu / "Merge visibile Layers...". You can choose to "Discard invisible layers" to get rid of the UV map.  
![EyeLashes08-removed_merged](https://user-images.githubusercontent.com/1881060/65986239-c0eb3700-e483-11e9-8926-4eff6d8076db.png)  
[13]: From the File menu "Export As...". Change the extension to "dds". From the options of DDS produce the same format that original eyelashes have.  
![EyeLashes09-exportDDS](https://user-images.githubusercontent.com/1881060/65986240-c0eb3700-e483-11e9-9ef1-2f4500c249c9.png)  
[14]: Drop the texture into Sb3UGS. Select it as source in the Images file list AND in the Texture list (or "Textures used"), then click "Replace". Attention here!!!  
![EyeLashes10-texture_replacement](https://user-images.githubusercontent.com/1881060/65986241-c0eb3700-e483-11e9-9abd-6630d6430b7c.png)  
[15]: Remember which texture it was and where it came from! Yes, it was an external texture - external to the Animator in the head file. So the replacement took place NOT in the head file but in the external instead! For this reason the change indicator of external texture file is set now. And the head file is still unchanged.  
[16]: Switch to the external texture file and save it.  
![EyeLashes11-result](https://user-images.githubusercontent.com/1881060/65986242-c183cd80-e483-11e9-9e10-584c161c7686.png)