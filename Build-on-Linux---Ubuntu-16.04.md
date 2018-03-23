# Software Overview
### Compiled Software
*Prebuilt versions available for Windows/MacOS*
+ OpenCV 3 // *for video frame extraction & image processing*
+ CUDA [8 or 9]// *for GPU optimization*
+ COLMAP // *for photogrammetry - sparse & dense reconstruction*

### Python Libraries
Scripts are written for Python 2.7
+ virtualenv [optional, but recommended]
+ virtualenvwrapper [optional, but recommended]
+ numpy
+ piexif // *for reading/writing EXIF data*
+ fitparse // *for reading Garmin FIT data*

### Additional Software
+ Garmin VIRB Edit // *for extracting FIT data for video*
https://buy.garmin.com/en-US/US/p/573412
[Windows/MacOS only]
---

## Building on Linux (Ubuntu 16.04)
*Adapted from https://www.pyimagesearch.com/2016/10/24/ubuntu-16-04-how-to-install-opencv/*
1. Update existing packages & Libraries
```shell
$ sudo apt-get update
$ sudo apt-get upgrade
```
2. Install developer tools
```shell
$ sudo apt-get install build-essential cmake pkg-config
```

3. Install OpenCV image dependencies
```shell
$ sudo apt-get install libjpeg8-dev libtiff5-dev libjasper-dev libpng12-dev
```

4. Install OpenCV video dependencies
```shell
$ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
$ sudo apt-get install libxvidcore-dev libx264-dev
```

5. Install OpenCV GUI dependencies
```shell
$ sudo apt-get install libgtk-3-dev
```

6. Install OpenCV Optimization dependencies
```shell
$ sudo apt-get install libatlas-base-dev gfortran
```

7. Install Python Development Libraries
```shell
$ sudo apt-get install python2.7-dev python3.5-dev
```

8. Install CUDA //
http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html

8. Download & unzip OpenCV3 & OpenCV3 Contrib (contains proprietary librarys like SIFT/SURF)
*Replace ```3.4.1``` with most current version*
```shell
$ cd ~
$ wget -O opencv.zip https://github.com/Itseez/opencv/archive/3.4.1.zip
$ unzip opencv.zip
$ wget -O opencv_contrib.zip https://github.com/Itseez/opencv_contrib/archive/3.4.1.zip
$ unzip opencv_contrib.zip
```

9. Install ```pip```
```shell
$ cd ~
$ wget https://bootstrap.pypa.io/get-pip.py
$ sudo python get-pip.py
$ sudo rm -rf ~/get-pip.py ~/.cache/pip
```
If ```pip``` is already installed, make sure it is up-to-date
```python
python -m pip install --upgrade pip
```

10. Install & Setup Virtual Environment
*Optional, but recommended*
```shell
$ sudo pip install virtualenv virtualenvwrapper
```
Update ```~/.bashrc``` to include virtualenv commands
```shell
$ echo -e "\n# virtualenv and virtualenvwrapper" >> ~/.bashrc
$ echo "export WORKON_HOME=$HOME/.virtualenvs" >> ~/.bashrc
$ echo "source /usr/local/bin/virtualenvwrapper.sh" >> ~/.bashrc
$ source ~/.bashrc
```

11. Generate Python virtual environment
Here we are creating an environment named ```sg2018```, but feel free to choose another name (and update code accordingly)
```shell
$ mkvirtualenv sg2018 -p python2
```
To enable the virtual environment (important for installing & building libraries) - you will see ```(sg2018)``` before the command prompt if activated.
```shell
$ workon sg2018
```
To de-activate the virtual environment:
```shell
$ deactivate
```

12. Install NumPy (make sure virtualenv is activated)
```shell
$ pip install numpy
```

13. Install OpenCV (make sure virtualenv is activated)
```shell
$ cd ~/opencv-3.4.1
$ mkdir build && cd build
$ cmake \
    -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D INSTALL_C_EXAMPLES=OFF \
    -D OPENCV_EXTRA_MODULES_PATH = ~/opencv_contrib-3.4.1/modules \
    -D PYTHON_EXECUTABLE=~/.virtualenvs/sg2018/bin/python \
    -D BUILD_EXAMPLES=ON ..
```
Review output to ensure paths are provided for Python (2 or 3) "Interpreter", "Libraries", "numpy", and "packages path"

14. Compile OpenCV (use ```-j``` flag to compile with more than one processor, eg. ```$ make -j4``` will build with 4 processors)
```shell
$ make
$ sudo make install
$ sudo ldconfig
```

15. Ensure OpenCV libraries are exposed to Python 2
```shell
$ cd ~/.virtualenvs/sg2018/lib/python2.7/site-packages
$ ln -s /usr/local/lib/python2.7/site-packages/cv2.so cv2.so
```

16. Test OpenCV installation & Clean-up
Open Python
```shell
$ cd ~
$ workon sg2018
$ python
```
Import OpenCV and check version
```python
import cv2
cv2.__version__
```
Delete installation ZIP directories
```shell
$ cd ~
$ rm -rf opencv-3.4.1 opencv_contrib-3.4.1 opencv.zip opencv_contrib.zip
```

17. Install Python libraries (make sure virtualenv is activated)
```shell
$ pip install piexif fitparse
```

18. Install COLMAP
https://colmap.github.io/install.html
