요즘 머.. 파이썬 버전은 설치하기 쉬워져서..

    $ pip install opencv-contrib-python


c++ 버전으로 설치하는 법 다시 정리해본다.

참고자료: <br>
https://www.pyimagesearch.com/2018/08/15/how-to-install-opencv-4-on-ubuntu/ <br>
https://www.learnopencv.com/install-opencv-4-on-ubuntu-16-04/ <br>
https://webnautes.tistory.com/1186 <br>

### 기존 설치 버전 확인

    $ pkg-config --modversion opencv
    $ sudo find /usr/local/ -name "*opencv*" -exec rm -i {} \; # remove

### dependencies

    $ sudo apt-get install build-essential cmake unzip pkg-config
    $ sudo apt-get install libjpeg-dev libpng-dev libtiff-dev libjasper-dev
    $ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev v4l-utils
    $ sudo apt-get install libxvidcore-dev x264 #libx264-dev
    $ sudo apt-get install libgtk-3-dev # libqt4-dev
    $ sudo apt-get install libtbb-dev qt5-default
    $ sudo apt-get install libatlas-base-dev gfortran
    $ sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev 
    $ sudo apt-get install mesa-utils libgl1-mesa-dri libgtkgl2.0-dev libgtkglext1-dev  #opengl
    $ sudo apt-get install libgphoto2-dev libeigen3-dev libhdf5-dev doxygen


### compile and install with contrib modules

    $ cd opencv
    $ mkdir build
    $ cd build

    $ cmake -D CMAKE_BUILD_TYPE=RELEASE \
            -D CMAKE_INSTALL_PREFIX=/usr/local \
            -D INSTALL_C_EXAMPLES=ON \
            -D WITH_TBB=ON \
            -D WITH_EIGEN=ON \
            -D WITH_V4L=ON \
            -D BUILD_opencv_python2=OFF \
            -D WITH_PYTHON2=OFF \
            -D WITH_PYTHON3=ON \
            -D PYTHON3_EXECUTABLE=/home/mybrain/anaconda3/envs/py36/bin/python \
            -D PYTHON3_LIBRARY=/home/mybrain/anaconda3/envs/py36/lib/libpython3.6m.so.1.0 \
            -D PYTHON3_INCLUDE_DIR=/home/mybrain/anaconda3/envs/py36/include/python3.6m \
            -D PYTHON3_NUMPY_INCLUDE_DIRS=/home/mybrain/anaconda3/envs/py36/lib/python3.6/site-packages/numpy/core/include \
            -D PYTHON3_PACKAGES_PATH=/home/mybrain/anaconda3/envs/py36/lib/python3.6/site-packages \
            -D OPENCV_PYTHON3_INSTALL_PATH=/home/mybrain/anaconda3/envs/py36/lib/python3.6/site-packages \
            -D INSTALL_PYTHON_EXAMPLES=ON \
            -D WITH_QT=ON \
            -D WITH_OPENGL=ON \
            -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-4.1.0/modules \
            -D OPENCV_ENABLE_NONFREE=ON \
            -D BUILD_EXAMPLES=ON \
            -D WITH_OPENCL=OFF ..

    $ cmake -D WITH_CUDA=OFF -D BUILD_opencv_gpu=OFF -D BUILD_opencv_gpuarithm=OFF \
            -D BUILD_opencv_gpubgsegm=OFF -D BUILD_opencv_gpucodec=OFF \
            -D BUILD_opencv_gpufeatures2d=OFF -D BUILD_opencv_gpufilters=OFF \
            -D BUILD_opencv_gpuimgproc=OFF -D BUILD_opencv_gpulegacy=OFF \
            -D BUILD_opencv_gpuoptflow=OFF -D BUILD_opencv_gpustereo=OFF \
            -D BUILD_opencv_gpuwarping=OFF ..

    $ make -j8
    $ sudo make install


### 에러 이슈
 - LAPACK: https://github.com/opencv/opencv/issues/9953
 - python: ccmake 로 python2 끄면 됨
 - videoio 안 됨.. python api랑 충돌..?
 - binidng_gen = OFF 해야함.. 왜..?


### 4.1.0 이슈
 - pkg-config 기본 지원 종료.. 두 가지 해결책이 있다.
 - `OPENCV_GENERATE_PKGCONFIG=ON` 으로 .pc file 생성
 - cmake 이용
   ```
   cmake_minimum_required(VERSION 3.1)

   project( toyset )
   # Enable C++11
   set(CMAKE_CXX_STANDARD 11)
   set(CMAKE_CXX_STANDARD_REQUIRED TRUE)

   find_package(OpenCV REQUIRED)
   include_directories( ${OpenCV_INCLUDE_DIRS} )

   # Take care of Qt dependencies
   find_package(Qt5 COMPONENTS Core Gui Widgets REQUIRED)

   # add required source, header, uiand resource files
   add_executable(${PROJECT_NAME} test.cpp)

   # link required libs
   target_link_libraries(${PROJECT_NAME} Qt5::Core Qt5::Gui Qt5::Widgets ${OpenCV_LIBS})
   target_link_libraries( ${PROJECT_NAME} ${OpenCV_LIBS} )
   ```
   ```
   $ mkdir build && cd build
   $ cmake ..
   $ cmake --build . --config Release
   ```

