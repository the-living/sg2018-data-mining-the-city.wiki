# Software Overview
### Compiled Software
*Prebuilt versions available for Windows/MacOS*
+ [OpenCV 3](https://opencv.org/) *for video frame extraction & image processing*
+ [CUDA](https://developer.nvidia.com/cuda-zone) *for GPU optimization*
+ [COLMAP](https://colmap.github.io/index.html) *for photogrammetry - sparse & dense reconstruction*

### Python Libraries
Scripts are written for Python 2.7
+ [virtualenv](https://virtualenv.pypa.io/en/stable/) *optional, but recommended*
+ [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/) *optional, but recommended*
+ [numpy](http://www.numpy.org/)
+ [piexif](http://piexif.readthedocs.io/en/latest/functions.html) *for reading/writing EXIF data*
+ [fitparse](https://github.com/dtcooper/python-fitparse) *for reading Garmin FIT data*
+ [utm](https://pypi.python.org/pypi/utm) *for converting lat/long coordinates to UTM projection

### Additional Software
+ [Garmin VIRB Edit](https://buy.garmin.com/en-US/US/p/573412) *for extracting FIT data for video & stitching 360° videos [Windows/MacOS only]*
---
# Building on Linux (Ubuntu 16.04)
*Adapted from https://www.pyimagesearch.com/2016/10/24/ubuntu-16-04-how-to-install-opencv/ and https://colmap.github.io/install.html*

#### INSTALL DEPENDENCIES
1. Update existing packages & Libraries
```shell
$ sudo apt-get update
$ sudo apt-get upgrade
```
2. Install developer tools
```shell
$ sudo apt-get install \
    build-essential \
    cmake \
    pkg-config
```

3. Install OpenCV image dependencies
```shell
$ sudo apt-get install \
    libjpeg8-dev \
    libtiff5-dev \
    libjasper-dev \
    libpng12-dev
```

4. Install OpenCV video dependencies
```shell
$ sudo apt-get install \
    libavcodec-dev \
    libavformat-dev \
    libswscale-dev \
    libv4l-dev \
    libxvidcore-dev \
    libx264-dev
```

5. Install OpenCV GUI dependencies
```shell
$ sudo apt-get install libgtk-3-dev
```

6. Install OpenCV Optimization dependencies
```shell
$ sudo apt-get install \
    libatlas-base-dev \
    gfortran
```

7. Install Python Development Libraries
```shell
$ sudo apt-get install \
    python2.7-dev \
    python3.5-dev
```

8. Install COLMAP Dependencies
```shell
$ sudo apt-get install \
    libboost-all-dev \
    libeigen3-dev \
    libsuitesparse-dev \
    libfreeimage-dev \
    libgoogle-glog-dev \
    libgflags-dev \
    libglew-dev \
    qtbase5-dev \
    libqt5opengl5-dev
```

9. Install latest NVIDIA drivers
This must be done from the command-line environments -- installing with the GUI active will generally cause errors. Enable CLI with ```ctrl+alt+f2``` -- you will need to login with username + password
*...*
*Delete old drivers*
```shell
$ sudo apt-get purge nvidia*
```
*Install latest drivers*
```shell
$ sudo add-apt-repository ppa:graphics-drivers/ppa
$ sudo apt update
$ sudo apt install nvidia-390
```
*Verify driver installation*
```shell
$ lsmod | grep nvidia
```
*Reboot to GUI*
```shell
$ sudo reboot
```

#### INSTALL CUDA
http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html
1. Verify CUDA-Capable GPU
```shell
$ lspci | grep -i NVIDIA
```
2. Verify [gcc](https://gcc.gnu.org/) is installed
```shell
$ gcc --version
```
3. Install kernel headers & dev packages
```shell
$ sudo apt-get install linux-headers-$(uname -r)
```
4. [Download CUDA 9.1 Runfile](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604)
Select "runfile (local)" option > Base Installer
5. Install CUDA
You can skip installing the NVIDA driver, as we have already updated to the latest version. Follow the text prompts & change path names accordingly.
```shell
$ cd ~/Downloads
$ sudo sh cuda_<version>_linux.run
```

#### INSTALL PYTHON LIBRARIES
Make sure virtualenv is activated with ```workon sg2018```
1. Install with ```pip```
```shell
$ pip install piexif fitparse
```

#### INSTALL OPENCV
1. Download & unzip OpenCV3 & OpenCV3 Contrib (contains proprietary librarys like SIFT/SURF)
*Replace ```3.4.1``` with most current version*
```shell
$ cd ~
$ wget -O opencv.zip https://github.com/Itseez/opencv/archive/3.4.1.zip
$ unzip opencv.zip
$ wget -O opencv_contrib.zip https://github.com/Itseez/opencv_contrib/archive/3.4.1.zip
$ unzip opencv_contrib.zip
```

2. Install ```pip```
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

3. Install & Setup Virtual Environment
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

4. Generate Python virtual environment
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

5. Install NumPy (make sure virtualenv is activated)
```shell
$ pip install numpy
```

6. Install OpenCV (make sure virtualenv is activated)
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

7. Compile OpenCV (use ```-j``` flag to compile with more than one processor, eg. ```$ make -j4``` will build with 4 processors)
```shell
$ make
$ sudo make install
$ sudo ldconfig
```

8. Ensure OpenCV libraries are exposed to Python 2
```shell
$ cd ~/.virtualenvs/sg2018/lib/python2.7/site-packages
$ ln -s /usr/local/lib/python2.7/site-packages/cv2.so cv2.so
```

9. Test OpenCV installation & Clean-up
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

#### INSTALL COLMAP
https://colmap.github.io/install.html
We will build the applications in the directory ```~/DEV```, so adjust code if building elsewhere.
NOTE: Some functionality will not be available if CUDA is not installed prior to building COLMAP.

1. Install Ceres Solver
http://ceres-solver.org/
```shell
$ cd ~/DEV
$ sudo apt-get install \
    libatlas-base-dev \
    libsuitesparse-dev
$ git clone https://ceres-solver.googlesource.com/ceres-solver
$ cd ceres-solver
$ mkdir build
$ cd build
$ cmake .. -DBUILD_TESTING=OFF -DBUILD_EXAMPLES=OFF
$ make
$ sudo make install
```

2. Build COLMAP
```shell
$ cd ~/DEV
$ git clone https://github.com/colmap/colmap
$ cd colmap
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

3. Run COLMAP
If you run into issues/errors, close terminal and open a new window. Restarting may also be necessary.  

*Headless CLI mode*
```shell
$ colmap -h
``` 
*GUI Mode*
```shell
$ colmap gui
```