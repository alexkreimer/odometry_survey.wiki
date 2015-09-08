[Real-Time Localization and 3D Reconstruction](https://hal.archives-ouvertes.fr/hal-00091145/document)

**Objective**: Describes a method that estimates a motion of the camera and the 3d structure of the scene.
**Summary**: The paper presents an incremental bundle adjustment procedure to estimate camera motion and scene structure.  BA adjusts parameters of last n cameras (extrinsics only) and 3d points visible in these views. Additionally re-projection error for N last frames are optimized.  This is the meaning of "incremental". Optimization algorithm is a sparse LM as described in Hartley&Zisserman.

Initialization of camera pose parameters (used to feed BA): given a triplet of camera poses (C[i-2], C[i-1], C) where C[i-2] and C[i-1] are known feature points are matched across three views, 3d points are reconstructed from 2 known cameras and then 3 point perspective pose estimation problem is solved to determine C (Grunert's pose estimation algorithm).  Structure is estimated only for keyframes: frames that are as far away as possible but still contain some predefined number of features.

The authors user Harris corners and match them based on ZNCC score.

The method is monocular.  Initial camera location/orientation set as the global reference frame:  Nister's 5pt algorithm used to solve for R,T between initial pare of frames and then triangulate the 3d points. From this point on 3pt perspective pose estimation is used to determine the poses of other cameras. The paper does not talk about the initial choice of scale (probably chosen arbitrarily)

**Dataset**: created by the authors.  Camera mounted on the ground vehicle + RTK-DGPS. Velocity ~1.1m/s.  Sequence length 70 m, image size (512, 384) @ 7.5 fps.

Pros:
* Real time incremental BA
Cons:
* Small dataset
* Absolute error measure vs. GPS

\#harris \#semi-global \#LM \#real-time \#mono
