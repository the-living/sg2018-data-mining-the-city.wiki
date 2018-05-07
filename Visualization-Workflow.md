# Visualization Workflow
Contents:
1. [Unity Editor Overview](#unity-editor-overview)
2. [Template File Overview](#template-file-overview)
3. [Importing New Data](#importing-new-data)
4. [VR Visualization](#vr-visualization)
5. [Build Project](#build-project)
6. [Reference Scripts](#reference-scripts)

Required software:
+ [Unity 3D](https://unity3d.com/)
   - [Documentation: Manual](https://docs.unity3d.com/Manual/index.html)
   - [Documentation: Scripting API](https://docs.unity3d.com/ScriptReference/index.html)
+ [Steam / SteamVR](https://store.steampowered.com/)
+ [HTC Vive Setup](https://www.vive.com/us/setup/vive/)

Unity 3D is a game engine we will be using to visualize our point cloud geometry, 360 video, and other data within a single development environment. We will leverage Unity as a fast and flexible framework for creating interactive, VR-compatible 3d applications with scripting in C#. Our workshop has already prepared the necessary Unity template file for each group to import their own unique data set. As such, we will not go over the initial setup and preparation of this template file. Those interested in scripting and Unity development can refer to the existing Unity documentation as well as a list of reference scripts we used.

---

## Unity Editor Overview
Please review this [Unity video tutorial](https://unity3d.com/learn/tutorials/topics/interface-essentials/interface-overview) to get a quick overview of the Unity Editor user interface.

---

## Template File Overview
Download the template file [here](https://theliving.box.com/s/7gvg7x6pd0a8djg9quu9xcc8yznoqcvu). Extract the template file into your working directory. This will be where your Unity file will be located. 

Open Unity and click the _Open_ icon located near the top right side of the window. Select the _SGTemplate_ folder you extracted. The project should load into the Unity Editor. This might take some time as it is importing in all the template assets. If the scene is blank, or if the scene is named _Untitled Scene_ go to _File -> Open Scene_, navigate to the _Scenes_ folder and select _SGTemplate_ to open. If scene is blank, select 'fused 1.ply' file under Assets/Data directory, right-click and choose "Reimport". This will force the reimport of the missing file (don't worry if it takes 4+ minutes, it's expected). 

After the scene is loaded press the _Play_ button located in the top center of the Unity Editor to preview the project. Here are the existing key bindings:

- Rotate Camera - _hold Right Mouse Button down and move mouse_
- Move Camera - _press W to move forward, A to move left, S to move back, D to move right_
- Move Camera Fast - _hold Shift + W, A, S, D_
- Move To Beginning Of Path - _press 1_
- Play / Pause Path - _press Space to toggle between Play and Paused modes_
- Lock / Unlock Movement & Rotation - _press R to toggle between Lock and Unlock modes_
- Point Cloud Depth Map Shader - _press Z_
- Point Cloud RGB Shader - _press X_
- Play 360 Video - _press B_
- Hide 360 Video - _press V_

Press the _Play_ button again to exit out of the game preview mode. Please find the _Hierarchy_ tab in the Unity Editor. We will now review the six objects in this list. Click on each object to see them highlighted in the _Scene_ window as well as revealing their properties in the _Inspector_ tab:

- PointCloud - _point cloud reconstruction geometry object; takes .ply files as input mesh geometry_
- CameraPath - _camera path object; controls CameraRig position and takes as input camera_track.csv_
- CameraRig - _empty game object; parent of MainCamera, allows CameraPath to override viewer position in VR_
   - MainCamera - _camera object; main camera in scene, draws Skybox_
- 360Video - _video player object; source .mp4 video will be played as Skybox material texture_
- Control - _empty game object; contains SwitchCamera and FlyCamera script components_

Please find the _Project_ tab in the Unity Editor. We will now review the folders and files in this list. Click on each object to reveal their properties in the _Inspector_ tab:

- Data - _folder for all required data files_
   - fused1.ply - _point cloud file_
   - 02_360.mp4 - _360 video footage file_
   - camera_track.csv - _camera path and direction file_
- Materials - _folder for all material and texture files_
   - DepthGrayscale - _depth map material_
   - DepthGrayscale - _depth map shader_
   - rTexture - _render texture for Skybox 360 video material_
   - skybox1 - _material for Skybox 360 video_
   - skybox2 - _material for default Skybox_
- Pcx - _folder for point cloud importer asset package (includes materials and scripts)_
- Scenes - _folder for all scenes in project_
   - SGTemplate - _current scene_
- Scripts - _folder for all user created scripts_
   - CPC_CameraPathSG - _script for generating and animated camera path_
   - FlyCamera - _script for free camera control_
   - PostProcessDepthGrayscale - _script for depth map shader_
   - SwitchCamera - _script for camera mode toggling_
   - ToggleSkybox - _script to toggle Skybox 360 video_

---

## Importing New Data
There are three unique base files that each group will have at the end of the data gathering and reconstruction phase (note your file names might be different):
- fused.ply - _dense point cloud reconstruction_
- 360.mp4 - _360 video capture footage_
- camera_tracks.csv - _camera position and rotation_

These three files should be imported into your Unity project's _Data_ folder. Do this by right-clicking the _Data_ folder and selecting _Import New Asset_. After you have imported these new assets:

- To place the **.ply** file in the scene, click and drag your .ply file from the _Project_ tab into the _Hierarchy_ tab
   - you should see the object appear in the _Scene_ window
   - rename this object in the _Hierarchy_ tab to "PointCloud"
   - set the object's _Transform_ in the _Inspector_ tab to: Position 0,0,0 / Rotation 0,0,0 / Scale 30,-30,30
- To place the **.mp4** file in the scene, click on the existing _360Video_ object in the _Hierarchy_ tab
   - click on the small circular icon next to the _Video Clip_ field in the _Video Player_ component in the _Inspector_ tab
   - select your new .mp4 file from the pop-up window
   - select the _rTexture_ file in the _Materials_ folder in your _Project_ tab
       - make sure the _size_ field in the _Inspector_ is the same resolution as your .mp4 file
- To place the **.csv** file in the scene, click on the existing _CameraPath_ object in the _Hierarchy_ tab
   - click on the small circular icon next to the _Camera Poses_ field in the _CPC_Camera Path SG (Script)_ component in the _Inspector_ tab
   - select your new .csv file from the pop-up window

---

## VR Visualization
In order to test the Unity file in VR, we will need enable XR support in Unity:
1. Find the Unity project settings located under the menu: _Edit -> Project Settings -> Player_
2. The _Project Settings_ will appear in the _Inspector Tab_
3. Make sure the box is checked next to _XR support_
4. Save your project and close Unity

You can now plug in your HTC Vive headset. Make sure SteamVR is detecting the headset and that there is an image on the headset display. Restart Unity and load your project. Press the play button and you should be able to view your project in VR using the Vive headset.

---

## Build Project
To share your project outside of the Unity Editor, you will need to create an executable build of your project. To do this, go to _File -> Build Settings_. You will be presented a list of platforms to build your project to. Select the _PC, Mac & Linux Standalone_ option and click the Build button. After you create a folder and name your executable, your project .exe along with all the necessary support files will be generated within that folder. Double-click the .exe file to run your project.

You can further customize your build by clicking the _Player Settings_ in the same _Build Settings_ window. The _Player Settings_ tab will appear in the Unity Inspector tab, allowing to change settings such as Resolution, Icon, Splash Image, and VR Settings.

---

## Reference Scripts

We would like to thank and attribute the following open source scripts and their developers:
- Point Cloud Importer:
[https://github.com/keijiro/Pcx](https://github.com/keijiro/Pcx), Unity Package:
[https://github.com/keijiro/Pcx/releases](https://github.com/keijiro/Pcx/releases)
- Camera Path Creator:
[https://assetstore.unity.com/packages/tools/camera/camera-path-creator-84074](https://assetstore.unity.com/packages/tools/camera/camera-path-creator-84074)
- Fly Camera:
[https://forum.unity.com/threads/fly-cam-simple-cam-script.67042/](https://forum.unity.com/threads/fly-cam-simple-cam-script.67042/)
- Depth Shader:
[http://williamchyr.com/tag/depth-texture/](http://williamchyr.com/tag/depth-texture/)

[in-progress]