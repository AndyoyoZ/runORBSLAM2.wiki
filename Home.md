Welcome to the runORBSLAM2 wiki!

https://github.com/raulmur/ORB_SLAM2
博客教程
 https://blog.csdn.net/u010128736/article/details/52808650
 https://blog.csdn.net/myarrow/article/details/53045405

Pangolin

 一 依赖项
  1. sudo apt-get install libglew-dev 
  2. sudo apt-get install cmake 
  3. sudo apt-get install libboost-dev libboost-thread-dev libboost-filesystem-dev  
  4. python 自带

 二 编译Pangolin
  $ git clone https://github.com/stevenlovegrove/Pangolin.git  
  $ cd Pangolin  
  $ mkdir build  
  $ cd build  
  $ cmake -DCPP11_NO_BOOST=1 ..  
  $ make  
  $ sudo make install  


Eigen3
  sudo apt-get install libeigen3-dev  

  下载 http://eigen.tuxfamily.org/index.php?title=Main_Page
  mkdir build
  cd build
  cmake ..
  make
  sudo make install


BLAS and LAPACK库

 sudo apt-get install libblas-dev
 sudo apt-get install liblapack-dev 



ORBSLAM2
  
  git clone https://github.com/raulmur/ORB_SLAM2.git ORB_SLAM2  
  cd ORB_SLAM2  
  chmod +x build.sh  
  ./build.sh  

遇到的问题：
1. error: ‘usleep’ was not declared in this scope usleep(3000);
  解决办法 
  在source文件的开头增加include
#include <unistd.h>

需要增加unistd.h的文件有：
Examples/Monocular/mono_euroc.cc
Examples/Monocular/mono_kitti.cc
Examples/Monocular/mono_tum.cc
Examples/RGB-D/rgbd_tum.cc
Examples/Stereo/stereo_euroc.cc
Examples/Stereo/stereo_kitti.cc
src/LocalMapping.cc
src/LoopClosing.cc
src/System.cc
src/Tracking.cc
src/Viewer.cc


ＴＵＭ数据集？

http://vision.in.tum.de/data/datasets/rgbd-dataset/download
./Examples/Monocular/mono_tum 
Vocabulary/ORBvoc.txt 
./Examples/Monocular/TUMX.yaml PATH_TO_SEQUENCE_FOLDER   

TUMX.yaml 修改为TUM1.yaml < freiburg1序列>,TUM2.yaml < freiburg2序列> or TUM3.yaml < freiburg3序列>

./Examples/Monocular/mono_tum Vocabulary/ORBvoc.txt 
./Examples/Monocular/TUM1.yaml 
../tum_data/rgbd_dataset_freiburg1_desk2/  









