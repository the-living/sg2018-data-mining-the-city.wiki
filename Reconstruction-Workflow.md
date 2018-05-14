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
<<<<<<< HEAD
These steps produces a sparse point-cloud model and camera poses using _Structure-from-Motion_ algorithms. The script ```scripts\process_video.py``` handles the entire sequence -- settings for the work directory path, input source video file, and input source FIT file are found at the top of the script.  
=======
This step produces a sparse point-cloud model and camera poses using _Structure-from-Motion_ algorithms.```scripts\process_video.py``` handles the following steps -- settings for the work directory path, input source video file, and input source FIT file are found at the top of the script.
>>>>>>> ca2833e715dd1d73814101e4083785d2e9ec934b

With the exception of steps 1 & 8, all steps of the reconstruction can be done using the COLMAP GUI.

1. __Extract images stills and data points from 360 video and FIT file__  
   From each timestamp of the video, the script generates 4 perspective projections along the cardinal directions (in our naming convention, __N__ corresponds with front-facing)  

  The script also extracts timestamped sensor data from the FIT file and saves it to ```image_data.json``` with each data key corresponding with the timestamp in the image filename

2. __Extract Features from Video Frames__  
   COLMAP extracts features (distinctive structures in the image pixels) using the SIFT algorithm that will be used to find relationships between multiple images.

3. __Find Matches between Images__  
  COLMAP searches for similar configurations of features across the input images. These pair-wise image matches will be the starting point for the reconstruction. We are using the _Vocab Tree_ matching method which pre-sorts the images into likely matches by similarity to speed up the reconstruction.

4. __Generate Sparse Reconstruction__  
   COLMAP uses the image feature matches to iteratively estimate the camera pose (position and rotation) and parameters to find corresponding projections of the features in 3D space. When a feature is seen by 3 or more camera positions, it is added to the sparse model.

5. __Merge Split Models__  
   Models are automatically split into 3-minute chunks (180 video frames) in the interest of processing time with a 10-frame overlap. This step recombines the split models into one using the positions of shared input images.

6. __Align Model__  
   Aligns the model to cartesian coordinates ("Manhattan world assumption") by searching input images for horizontal and vertical vanishing points, and applying the transform to the sparse reconstruction.

7. __Export PLY Sparse Model__  
   Saves PLY version of sparse model points for use in Unity and other 3D modeling environments.

8. __Export Camera Tracks as CSV__  
   Extracts camera translation & rotation from ```images.bin``` and exports as CSV position and orientation vector for use in Unity model.

---

## Post-Processing Sparse Models
The sparse reconstruction process generates models in the following folders:
```
model_directory/
-- sparse/
---- 0/
------ cameras.bin
------ images.bin
------ points3d.bin
-- sparse_aligned
---- 0
------ cameras.bin
------ images.bin
------ points3d.bin
-- sparse_ply
---- sparse_aligned.ply
---- camera_tracks.json
---- camera_tracks.csv
```
The ```sparse``` directory contains the raw (un-aligned) sparse models -- if the reconstruction was unable to find correspondences across the entire image set, there may be multiple models generated with incrementing folder numbers.  

The ```sparse_aligned``` directory contains the aligned versions of the sparse models -- this should be the primary model used for verification and dense reconstruction.  

The ```sparse_ply``` directory contains a PLY conversion of the 3D sparse point cloud, and the camera tracks (position + orientation) in both JSON and CSV format for use in Unity.  

Before generating the dense reconstructions, it is recommended to verify the quality of the output model(s).

1. __Visualize Sparse Model in COLMAP__  
Load the model into COLMAP by using ```File / Import Model``` and select the directory containing the _.bin_ files. Use ```Render / Render Options``` to change the visualization settings (eg. decrease camera size, increase point size). You can double-click on cameras to see image matches and features used in the reconstruction (highlighted in pink).

2. __Export Sparse Model to FINAL folder__  
Inspected and approved sparse models should be saved to a new directory, titled ```final```. Export the binary files from the COLMAP GUI using ```File > Export model```. You can also save a human-readable TXT version of the files using ```File > Export model as text``` that can be parsed for use in other software packages. Details of the format of these text files can be found [in the COLMAP documentation](https://colmap.github.io/format.html#text-format).

---

## Dense Reconstruction [Automatic]
These steps produce a dense model from an input sparse model using _Multi-view Stereo_ algorithms. The script ```scripts/dense_reconstruction.py``` handles the entire sequence by calling COLMAP commands using the CLI (the dense reconstruction process can also be executed through the COLMAP gui).

Dense reconstruction requires a CUDA-enabled GPU with sufficient on-board memory. On a single GTX 1080 Ti card, a 3-minute walk takes approx. 6-8 hrs to complete dense reconstruction.

1. __Undistort Source Images__  
Images from the reconstruction ```images``` folder are pre-processed to remove any spherical distortion from the lenses. Since our process is using computed perspective projections, the input images are already undistorted. This step also generates the ```dense``` directory which will contain all of the output files.

2. __Multi-View Stereo__  
Using the projected sparse points and images with matching features, COLMAP predicts the depth and normal for all pixels in the undistorted source images. This process occurs in two passes - the _photometric_ pass calculates this data per image, producing estimations for each pixel, and the second _geometric_ pass which cross-references the output across matched images, culling unreliable predictions and confirming depths and normals that correspond across multiple matched images.

<<<<<<< HEAD
3. __Fusion__  
The per-pixel data from the _geometric_ stereo calculations is projected back into 3D space with color data from contributing images, and the results are fused into one dense point-cloud (in PLY format).
=======
[in-progress]
>>>>>>> ca2833e715dd1d73814101e4083785d2e9ec934b
