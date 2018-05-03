# Reconstruction Workflow
Contents:
1. [Sparse Reconstruction](#sparse-reconstruction-automatic)
2. [Post-Processing Sparse Models](#post-processing-sparse-models)
3. [Dense Reconstruction](#dense-reconstruction-automatic)

Required software:
+ [COLMAP](https://github.com/colmap/colmap)
   - [Documentation](https://colmap.github.io)
   - Reconstruction Tutorial: [Video](https://youtu.be/P-EC0DzeVEU) / [Text](https://colmap.github.io/tutorial.html)
   - [Installation Instructions](https://colmap.github.io/install.html)
   - [Pre-built Binaries (Mac/Windows) + Vocab Tree BINs](https://demuc.de/colmap/#download)

3D reconstructions are generated using _Structure-from-Motion_ via the software __COLMAP__. Because this process is very computationally intensive and requires the an CUDA-enabled GPU, we will be generating the models during the workshop using an automated workflow running on remote desktops that have already been setup with the required software.
<br><br>If you are interested in setting up the workflow on your own machine, we've provided instructions here: [Build on Linux (Ubuntu 16.04)](Build-on-Linux-[Ubuntu-16.04])

---

## Sparse Reconstruction [Automatic]
This step produces a sparse point-cloud model and camera poses using _Structure-from-Motion_ algorithms.```scripts\process_video.py``` handles the following steps -- settings for the work directory path, input source video file, and input source FIT file are found at the top of the script.

1. __Extract images stills and data points from 360 video and FIT file__
   - From each timestamp of the video, the script generates 4 perspective projections along the cardinal directions (in our naming convention, __N__ corresponds with front-facing)
   - The script also extracts timestamped sensor data from the FIT file and saves it to ```image_data.json``` with each data key corresponding with the timestamp in the image filename

2. __Extract Features from Video Frames__
   - COLMAP extracts features (distinctive structures in the image pixels) using the SIFT algorithm that will be used to find relationships between multiple images.

3. __Find Matches between Images__
  - COLMAP searches for similar configurations of features across the input images. These pair-wise image matches will be the starting point for the reconstruction. We are using the _Vocab Tree_ matching method which pre-sorts the images into likely matches by similarity to speed up the reconstruction.

4. __Generate Sparse Reconstruction__
   - COLMAP uses the image feature matches to iteratively estimate the camera pose (position and rotation) and parameters to find corresponding projections of the features in 3D space. When a feature is seen by 3 or more camera positions, it is added to the sparse model.

---

## Post-Processing Sparse Models
The sparse reconstruction process generates three files in the ```sparse``` folder:
```
model_directory/
-- sparse/
---- 0/
------ cameras.bin
------ images.bin
------ points3d.bin
```
1. __Visualize Sparse Model in COLMAP__
Load the model into COLMAP by using ```File / Import Model``` and select the directory containing the _.bin_ files. Use ```Render / Render Options``` to change the visualization settings (eg. decrease camera size, increase point size). You can double-click on cameras to see image matches and features used in the reconstruction (highlighted in pink).

2. __Generate Human-Readable TXT of Sparse Model__
The standard output are fast-loading Binary files, but we can also generate TXT versions for parsing in other software using ```File > Export model as text```. Details of the contents of these files can be found [in the COLMAP documentation](https://colmap.github.io/format.html#text-format).

3. __Generate Sparse PLY Model__
This exports a .ply model of the sparse 3D points that can be imported into Unity and other 3D modelling software.
Use ```File / Export model as...```, select the directory and name the model ```my_sparse_model.ply```, select ```PLY``` as the output format, and save.

4. __Generate Camera Tracks CSV__
[In-progress] LV

---

## Dense Reconstruction [Automatic]

[in-progress]