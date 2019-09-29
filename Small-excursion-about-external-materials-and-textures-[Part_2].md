The files are taken from Honey Select release version, but the principle applies to all Unity based games.

Start Sb3UGS and open ca_head_06.unity3d alone.  
![ExternalMatsAndTexs2-01](https://user-images.githubusercontent.com/1881060/65832320-38716880-e2c2-11e9-9e69-e518612e121e.jpg)  
ca_head_06.unity3d has one external reference which is always shown **checked**.

If you open another file which is unreferenced then this will be added to the list **unchecked**.
![ExternalMatsAndTexs2-02](https://user-images.githubusercontent.com/1881060/65832328-55a63700-e2c2-11e9-84e5-830769e782e0.jpg)  
Here mat_cha_02.unity3d has been opened.

Check that entry to link the current file with this file. The link is one way only. It points to mat_cha_02.unity3d in this case, but mat_cha_02.unity3d will not get linked to ca_head_06.unity3d. You will get a message for this in the Log window.

Open the "Material & Texture Animator" by double clicking some materials and/or textures in mat_cha_02.unity3d.

Switch to ca_head_06.unity3d, open Animator p_acs_head_veil_hut and select MeshRenderer acs_head_veil_hut_base. Open the selection for materials.  
![ExternalMatsAndTexs2-03](https://user-images.githubusercontent.com/1881060/65832343-6bb3f780-e2c2-11e9-8466-ba6a975c4516.jpg)

When you switch the material to such an external asset the material and textures are not copied into your file. You will not find a tab for Materials and Textures in your file. The submesh just references this material.
![ExternalMatsAndTexs2-04](https://user-images.githubusercontent.com/1881060/65832364-c77e8080-e2c2-11e9-8f87-75bc94e13e31.jpg)
