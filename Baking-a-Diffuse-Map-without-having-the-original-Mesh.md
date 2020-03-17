The destination game here is KK, but the principle is universal.

1. Export the destination mesh and import it in Maya.

![image](https://user-images.githubusercontent.com/1881060/76866627-aefc2580-6864-11ea-8486-5987c91f6b1b.png)

2. Without having the original mesh, we make a copy of our destination. Prepare the mesh for UV editing by dropping the skin and welding the mesh. This allows to sew UVs easily later on.

3. Duplicate the material in `Hypershade` and assign it to the copied mesh. Open the `Connection Editor` to assign the source texture's **outColor** to this new material's **color**. Set the original texture's **outTransparency** to __`both`__ material's **transparency**.

![image](https://user-images.githubusercontent.com/1881060/76866657-b91e2400-6864-11ea-8cc6-01208316a5d5.png)

4. Use the `UV Toolkit` to its fullest to show the texture on the duplicated mesh. In this example the orignal shells are gone and have been sewn to a single shell. Proportions are nearly original. Therefore, the UVs leave the unity square, but the original texture's transparency covers that anyway.

5. Switch to the "Rendering" menu, and open Lighting/Shading -> `Transfer Maps...`  
Note the small trick for the Alpha map to use the **`identical`** path of the Diffuse color map!

![image](https://user-images.githubusercontent.com/1881060/76866685-c4714f80-6864-11ea-9d45-4b0de67e4186.png)