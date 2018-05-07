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
Download the template file here. Extract the template file into your working directory. This will be where your Unity file will be located. Load the template file into Unity by opening your Unity project directory. After the project is loaded press the _Play _button located in the top center of the Unity Editor to preview the project. Here are the existing key bindings:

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

Press the _Play _button again to exit out of the game preview mode. Please find the _Hierarchy_ tab in the Unity Editor. We will now review the six objects in this list. Click on each object to see them highlighted in the Scene window as well as revealing their properties in the Inspector tab:

- PointCloud - _point cloud reconstruction geometry object; takes .ply files as input mesh geometry_
- CameraPath - _camera path object; controls CameraRig position and takes as input camera_track.csv_
- CameraRig - _empty game object; parent of MainCamera, allows CameraPath to override viewer position in VR_
   - MainCamera - _camera object; main camera in scene, draws Skybox_
- 360Video - _video player object; source video will be played as Skybox texture_

---

## Importing New Data
There are four base files that each group will have at the end of the data gathering and reconstruction phase:
- sparse.ply _- sparse point cloud reconstruction_
- dense.ply _- dense point cloud reconstruction_
- 360.mp4 _- 360 video capture footage_
- camera_tracks.csv _- camera position and rotation_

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

[in-progress]