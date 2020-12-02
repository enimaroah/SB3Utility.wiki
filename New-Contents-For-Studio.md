### Integrating new contents into studio - the hard modded way

The studio begins with loading all AssetBundleManifests files. They are stored in the **abdata** folder without extension. But they are regular AssetBundle files.

In this example we add some sounds. So the AssetBundleManifest file had been named **studioNewSounds**.
![image](https://user-images.githubusercontent.com/1881060/100921051-4fba7000-34dc-11eb-80c8-e2b769c322ec.png)

This brings us to the counterpart of list files which integrate all other contents like accessories, clothes, heads, animations, etc. For the studio the list files are stored in studio/info. As can be seen in the AssetBundleManifest our list file for new sounds is called **NewSounds.unity3d**.

![image](https://user-images.githubusercontent.com/1881060/100922681-78dc0000-34de-11eb-8149-a7f26e56f3e5.png)
