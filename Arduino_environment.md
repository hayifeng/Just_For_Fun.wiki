### Arduino环境搭建

Arduino环境搭建还是比较简单，直接从官网上下载IDE直接安装即可，并且各个操作系统平台都提供相应版本。
但是官网上提供的IDE对我们来说太简易了，不太好用。所以我会推荐你们使用一些好用的工具。

#### linux下环境搭建

* Arduino IDE

去[官网下载页面](http://www.arduino.org/downloads)下载linux版本安装包。</br>
![](http://i2.buimg.com/7423062838dfb0ebt.jpg)</br>
下载回来的安装包应该是tar.xz的压缩格式，解压命令为：`tar xvJf <你的安装包文件>`,
解压完后，进入文件夹，就会有一个可执行文件，如图，绿色那个就是。</br>
![](http://i4.buimg.com/f45e897c0ed81549t.jpg)</br>
在当前目录输入`./arduino`命令即可打开软件了。

* PlatformIO

在[这里](http://playground.arduino.cc/Main/DevelopmentTools)介绍了很多实用的Arduino
开发工具，大家自己看一下，我不要求一定要使用其中的某一种，自己觉得好用就行。在linux平台，我比较
推荐[PlatformIO](http://platformio.org/platformio-ide)这个工具，这个IDE内部集成的[Atom
编辑器](https://atom.io/)，功能齐全，也很好用，安装还算比较简单。</br>
![](http://cdn.platformio.org/images/platformio-ide-laptop.5d785317.png)</br>
直接在官网首页下载，我推荐直接下载`.deb`包，下载完后直接在终端运行命令`sudo dpkg -i <你安装包的名字>`
没报错的话就说明安装成功。</br>
因为PlatformIO使用Atom作为它的编辑器，所以从某个角度来说，你也可以理解为PlatformIO是Atom的
一个插件，所以我们直接运行Atom。</br>
第一次打开Atom的时候，它会默认安装PlatformIO插件，你不要做任何操作，需要等一段时间，等安装完后
重启Atom即可。怎么使用的话你们参考[这个页面](http://docs.platformio.org/en/latest/ide/atom.html#installation)
,说得很详细，我简单说一下几个你们要特别注意的地方：<br>

1. 怎么创建工程。

  使用一个PlatformIO工程首先需要初始化工程，如图选择项，然后选择你的目标板型号，比如我们uArm机械臂就是Arduino Uno，
  还有选择你要初始化的工程，在线说明文档都说的比较详细，你们自己好好看看。<br>
  ![](http://docs.platformio.org/en/latest/_images/ide-atom-platformio-quick-start-1.png)</br>
  初始化工程后，会在你的工程文件夹下面添加`lib`，`src`两个文件夹，`src`文件夹下面是放你的主文件
  `main.cpp`或`*.ino`文件，`lib`文件夹下面是放你自己的库文件，这个文件夹下面默认有一个readme.txt文件，
  自己看一下，这个文件会教你怎么安排你的文件存放位置。我现在以`UF_uArm_Metal-master`工程为例，
  文件结构如图：</br>
  ![](http://i4.buimg.com/28f401c88eac5a7ct.jpg)</br>
  工程建立完了以后，记得编译一下，看有什么问题没。

2. 记得添加udev rules文件。

  linux从2.6版本以后采用udev管理设备，如果不安装udev rules文件，我们在连接板子访问串口的时候
  会报错，更不说还要把程序下到板子里面去。所以安装完IDE后，先下载[99-platformio-udev.rules](https://github.com/platformio/platformio/blob/develop/scripts/99-platformio-udev.rules),
  然后放在`/etc/udev/rules.d/99-platformio-udev.rules`位置，然后使之生效还要执行命令：
  `sudo service udev restart`或者`sudo udevadm control --reload-rules`，`sudo udevadm trigger`</br>
  完了以后点击`Upload`，看能不能上传程序到板子里面去。

* 其他

除了上面这两个我推荐的IDE以外，还有其他一些开发工具，比如命令行下面的工具链，eclipse插件等等，我就不介绍了，你们自己去看。

#### windows下环境搭建

* Arduino IDE

windows下面安装Arduino IDE和Linux一样，去官网上下载安装包直接安装即可。

* Virtual Studio

在windows下面Arduino开发我最推荐使用的工具就是virtual studio，功能强大，使用方便。
安装Arduino插件即可使用。具体安装方法就是在`工具->扩展与更新->联机->搜索 Arduino IDE`，安装
完后重启VS就可以使用了。

* 其他

windows下面开发arduino的工具还是有很多的，比如还有`PROGRAMINO IDE`，功能还是蛮有吸引力的，但是
是收费的，不过有14天的试用，你们可以自己安装用用，我就不详细介绍了，还有一些其他工具，[这里](http://playground.arduino.cc/Main/DevelopmentTools)都有介绍。

#### 参考链接

* Arduino官网：[http://www.arduino.org](http://www.arduino.org/)
* Arduino开发网站:[https://www.arduino.cc](https://www.arduino.cc/)
* Arduino中文网站：[http://www.arduino.cn](http://www.arduino.cn/)
