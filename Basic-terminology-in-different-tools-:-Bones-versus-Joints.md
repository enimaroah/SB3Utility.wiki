![image](https://user-images.githubusercontent.com/1881060/71558227-10c0a680-2a51-11ea-9256-0883aa9b9fd5.png) 

cf_j_ring04_L is a leaf joint, in Maya. But in Sb3UGS you see Transforms and Bones.

To make is short, the naming "Bones" in Sb3UGS is wrong. But I will leave it as it is only for traditional reason. 

![image](https://user-images.githubusercontent.com/1881060/71558257-541b1500-2a51-11ea-8155-055747aa1fe6.png) 

The same scene in Sb3UGS. Huh, where is the leaf joint/bone?

Sb3UGS shows only bones of the list in the hierarchy below the SkinnedMeshRenderer node in the Object Tree.
And it shows bones from its joint position growing bigger against its root which is the parent bone.

![image](https://user-images.githubusercontent.com/1881060/71558281-a2c8af00-2a51-11ea-893a-fead489c42da.png)

cf_j_ring03_L is not a leaf bone, but the last in the chain which the body has weights for.
The meaning of this? When you rotate cf_j_ring04_L - the real leaf - no vertex will change its position. The body mesh has no weights for it.

You could delete the animation track and the Transform in the hierarchy and the animation would look the same.

Not so, if you would make cf_j_ring04_L a bone with weights for it in the tips of that ring finger. Then the animation track with the same name would be considered when the animation is played.