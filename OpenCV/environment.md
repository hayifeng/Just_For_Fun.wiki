####OpenCV环境搭建
#####Linux
我的Linux环境是Ubuntu15.10，OpenCV版本是3.0.0
* 安装依赖包

        sudo apt-get install build-essential
        sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
        sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev

* 下载OpenCV源码

  源码可以到[OpenCV github](https://github.com/Itseez/opencv)上下载。

      如果只是安装OpenCV的话，我建议直接下载zip打包文件。fork到自己仓库再克隆到本地，网速渣的时候会想死，源码大小有几百兆。

* 编译安装

  因为编译完后会产生makefile、可执行文件，还有其他一些文件，所以一般会先在安装目录下创建一个临时文件夹。然后再切换到该文件夹里执行cmake生成Makefile。
     
      cd ~/opencv
      mkdir release
      cd release
      cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX= /usr/local ..

 完了以后会在该目录下产生Makefile文件，编译安装即可。

      make
      sudo make install

* 安装过程中可能会出现的问题
  * 卡在这一步：

    ICV: Downloading ippicv_linux_20140513.tgz...

        提示下载ippicv失败。先再尝试一次是否能下载，若还是不能，要么手动下载该文件并放到正确的位置，要么cmake的时候加上参数-DWITH_IPP=OFF禁掉这个功能，但是禁掉以后就不能用这个功能了哦，所以建议最好采用第一个方法。
ippicv可以在[这里](https://github.com/Itseez/opencv_3rdparty/tree/ippicv/master_20151201/ippicv)手动下载。
  * cmake的时候报错： 

    CMake Error: The source directory "/usr/local" does not appear to contain CMakeLists.txt.

        我出现这个问题的背景是源码我是直接从github上克隆到本地的，我不确定是不是因为下载过程中文件损坏或下载不全导致的，我换成以前下载的3.0.0源码zip包，顺利安装没有出现这个问题。如果你出现这个问题，建议换个源码版本试试。

* 测试是否安装成功。
  * 创建一个opencv程序，比如DisplayImage.cpp，在当前目录下读取图片picture.jpg，然后再显示出来。
    ```cpp
	#include "opencv2/opencv.hpp"
	
	using namespace cv;
	
	int main(int argc,char ** argv){
		
		Mat image = imread("picture.jpg");
		namedWindow("test");
		imshow("test",image);
		
		waitKey(0);
		return 0;
	}
    ```
  * 创建CMakeList.txt文件，文件内容应该像下面这个样子：

          project( DisplayImage )
          find_package( OpenCV REQUIRED )
          add_executable( DisplayImage DisplayImage )
          target_link_libraries( DisplayImage ${OpenCV_LIBS} )

  * 生成可执行文件。完了以后该目录下应该会出现DisplayImage可执行文件。

		cmake .
		make

  * 执行并查看运行结果

          ./DisplayImage

  如果没有问题的话，这时候就会显示图片了。表示opencv安装成功，可以愉快的使用了。
#####Windows
windows下主要开发平台是Virtual Studio，有关VS的opencv配置请参考[这里](http://blog.csdn.net/poem_qianmo/article/details/19809337)