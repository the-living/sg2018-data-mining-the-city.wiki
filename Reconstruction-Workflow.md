# Reconstruction Workflow
1. Copy Data from SD Card
First we need to copy the raw video & data files from the camera. This is completed in two steps to save the raw footage, and then save the stitched 360 video via __VIRB Edit__ which provides us with a data file clipped to the video duration. If you don't plan to use the 360 video, select the lowest quality settings (4K & Low Quality) to speed up the stitching process.
*__VIRB Edit__ only works on Windows or Mac, so this step will need to happen on a separate machine from the reconstruction.*
    + Copy front & back RAW Fisheye MP4 files to local directory
    + Open VIRB Edit, Select ```Import Clips & Photos```
    + Select ```Import Selection```
    + Click to select desired clip(s), choose desired settings, and click ```Import```.
    + Once the clip is finished processing, find it in __VIRB Edit__'s ```Media Library```, right click on the file and select ```Export G-Metrix```. Select the folder you saved the two raw MP4s as the output directory. This will save out the _.fit_ file which contains the HR sensor and GPS data.

2. Extract Audio track & frame grabs from RAW MP4
The 4-channel audio from the camera is saved to both the front and back MP4s, so you only need to extract it from one video. The frame grabs from each video will be used to create the mask template.
    + Navigate to the folder containing the RAW videos
```shell
$ cd /path/to/videos
```

    + Use ```ffmpeg``` to extract the audio as an AAC file. The ```-i``` flag points to the source video, the ```-vn``` flag ignores the video track, and the ```-acodec copy``` flag copies the audio track as-is from the file.
```shell
$ ffmpeg -i /path/to/video.MP4 -vn -acodec copy /path/to/video.MP4.audio.aac
```

    + Use ```ffmpeg``` to extract a frame from each RAW MP4. Since we'll be using Photoshop to create the mask, pick a time in the video where the helmet is clearly visible. The ```-ss``` flag indicates the timestamp to grab, the ```-vframes 1``` flag indicates we only want one frame, and the ```-q:v 2``` flag indicates the quality of the saved image (1 is highest).
```shell
$ ffmpeg -ss 00:0X:XX -i /path/to/video_front.MP4 -vframes 1 -q:v 2 out_front.jpg
$ ffmpeg -ss 00:0X:XX -i /path/to/video_back.MP4 -vframes 1 -q:v 2 out_back.jpg
```

3. Create JSON file for Reconstruction Settings
Follow the template below to make sure all fields have the proper names. Our reconstruction script will use these files to find the source files, scripts, and generate the output at the correct location.
```json
{
    "NAME": "my_reconstruction",
    "COMPLETE": false,
    "COMPLETE_TIME": null,
    "VERBOSE": true,

    "WORK_DIR": "/path/to/my_reconstruction",
    "SCRIPT_DIR": "/path/to/sg2018-data-mining-the-city/scripts",
    "SKIP_LOAD": false,
    "SKIP_RECONSTRUCT": false,

    "FRONT_VIDEO": "/path/to/front_video.MP4",
    "BACK_VIDEO": "/path/to/back_video.MP4",
    "TIME_START": 0,
    "TIME_END": 600,
    "TIME_INTERVAL": 1,

    "EXIF_REF": "/path/to/sg2018-data-mining-the-city/ref/exif_ref.jpg",
    "FIT_REF": "path/to/fit_file.fit",

    "IMAGE_DIR": "images",
    "IMAGE_SCALE": 1,

    "PROCESS_SIFT": true,
    "FRONT_MASK": "/path/to/front_mask.jpg",
    "BACK_MASK": "/path/to/back_mask.jpg",
    "SAVE_SIFT": true,
    "SIFT_DIR": "sift_output"
}
```

    + _Identification Settings_
    It is recommended to keep ```VERBOSE``` set to ```true``` for diagnostics purposes. Leave the ```COMPLETE``` and ```COMPLETE_TIME``` as-is -- the script will update these after the reconstruction finishes (and use them to ignore any completed reconstructions if the script is restarted).
```json
{
    "NAME": "my_reconstruction",
    "COMPLETE": false,
    "COMPLETE_TIME": null,
    "VERBOSE": true
}
```
    + _Working Settings_
    Enabling ```SKIP_LOAD``` will skip the extraction of frames from the video (assuming frames have already been extracted to the "images" folder). Enabling ```SKIP_RECONSTRUCT``` will skip the reconstruction process. Make sure to choose a unique name for ```WORK_DIR``` so you don't overwrite another reconstruction.
```json
{
    "WORK_DIR": "/path/to/my_reconstruction",
    "SCRIPT_DIR": "/path/to/sg2018-data-mining-the-city/scripts",
    "SKIP_LOAD": false,
    "SKIP_RECONSTRUCT": false,
}
```
    + _Input File Settings_
    The ```TIME_START``` , ```TIME_END```, and ```TIME_INTERVAL``` settings indicate the start time and end time (in seconds) and extraction frequency (every x seconds) for the frames to be extracted from the video. ```EXIF_REF``` points to an example still image from the camera to copy the intrinsic camera parameters. ```FIT_REF``` points to the _.fit_ file containing the sensor data that corresponds with the selected videos.
```json
{
    "FRONT_VIDEO": "/path/to/front_video.MP4",
    "BACK_VIDEO": "/path/to/back_video.MP4",
    "TIME_START": 0,
    "TIME_END": 600,
    "TIME_INTERVAL": 1,

    "EXIF_REF": "/path/to/sg2018-data-mining-the-city/ref/exif_ref.jpg",
    "FIT_REF": "path/to/fit_file.fit"
}
```
    + _Output Image Settings_
    The ```IMAGE_SCALE``` setting allows you to rescale frames from their original resolution -- using a smaller scale (eg. 0.5) will speed up the reconstruction, but may result in less features & points in the output reconstruction. ```PROCESS_SIFT``` enables the extraction of [SIFT features](https://docs.opencv.org/3.3.0/da/df5/tutorial_py_sift_intro.html) using OpenCV with masking to eliminate feature detection in static areas (eg. the helmet) that may impact the quality of the reconstruction. ```FRONT_MASK``` and ```BACK_MASK``` point to B&W masks for the SIFT extraction process. ```SAVE_SIFT``` and ```SIFT_DIR``` enable saving of labeled images showing the detected SIFT features (not used in the reconstruction -- for visualization only).
```json
{
    "IMAGE_DIR": "images",
    "IMAGE_SCALE": 1,

    "PROCESS_SIFT": true,
    "FRONT_MASK": "/path/to/front_mask.jpg",
    "BACK_MASK": "/path/to/back_mask.jpg",
    "SAVE_SIFT": true,
    "SIFT_DIR": "sift_output"
}
```
4. Run reconstruction script
The reconstruction script reads the JSON of reconstructions, and builds them one by one. Once a reconstruction is complete, it will record the elapsed time and completion flag to the JSON and resave.
```shell
$ python /path/to/scripts/multi-reconstruct.py -v -i schedule.json
```
