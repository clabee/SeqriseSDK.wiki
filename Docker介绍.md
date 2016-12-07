### Docker简介
Docker是世界上领先的软件容器平台，使用Docker技术，能让应用软件运行在Linux、Mac OS、Windows等各种各样的平台中，有了Docker，软件的跨平台运行变得十分简单。

Docker提供了Docker中心的功能，用户可以将Docker镜像推送到公共[Docker Hub](https://hub.docker.com/)，也可以自建私有的Docker Registry（Docker注册中心），把Docker镜像推送到私有的Docker中心。这极大地方便了软件的分发、安装和运行。
### 安装Docker
- [Ubuntu下安装Docker](https://docs.docker.com/engine/installation/linux/ubuntulinux/)
- [Red Hat Linux下安装Docker](https://docs.docker.com/engine/installation/linux/rhel/)
- [CentOS下安装Docker](https://docs.docker.com/engine/installation/linux/centos/)
- [Fedora下安装Docker](https://docs.docker.com/engine/installation/linux/fedora/)
- [Debian下安装Docker](https://docs.docker.com/engine/installation/linux/debian/)
- [Arch Linux下安装Docker](https://docs.docker.com/engine/installation/linux/archlinux/)
- [CRUX Linux下安装Docker](https://docs.docker.com/engine/installation/linux/cruxlinux/)
- [mac下安装Docker](https://docs.docker.com/engine/installation/mac/)
- [windows下安装Docker](https://docs.docker.com/engine/installation/windows/)

### Docker镜像与容器
Docker引擎(Docker Engine)提供了支持镜像(images)和容器(containers)的核心技术，你可以使用`docker run hello-world`命令，在容器中执行镜像名为`hello-world`的程序。这个命令的解析如下图所示：

![img](https://raw.githubusercontent.com/wiki/clabee/SeqriseSDK/container_explainer.png)

使用Docker自底向上打包软件及其依赖的环境的交付物称为镜像(image)。镜像是运行时使用的文件系统和参数，没有状态并且不会改变。容器是镜像运行时的实例。容器可以被启动、终止和删除。

关于Docker镜像和容器的更详细介绍，请访问[Docker官方文档](https://docs.docker.com/engine/getstarted/step_two/)查看。

### 如何制作Docker镜像
制作Docker镜像分为两步，第一步是编写Dockerfile，第二步是使用`docker build`命令，读入Dockerfile，生成Docker镜像。

下面以bwa为例，演示如何制作Docker镜像。

#### 第一步 编写Dockerfile
你可你使用任意你喜欢的文本编辑器来编辑一个简短的Dockerfile。Dockerfile描述了如何把一个软件“烧制”成镜像，它告诉软件要在什么样的环境下运行，需要运行什么样的命令。

1 打开命令行终端窗口

2 输入`mkdir mydockerbuild`并按回车键，创建新目录
```
$ mkdir mydockerbuild
```
3 进入新建的目录
```
$ cd mydockerbuild
```
4 输入`touch Dockerfile`并回车，创建Dockerfile
```
$ touch Dockerfile
```
这时输入`ls`可以看到，当前目录下生成了Dockerfile

5 使用文本编辑器打开Dockerfile，可以使用可视化文本编辑器[Atom](https://atom.io/)或[Sublime](https://www.sublimetext.com/)，也可以使用基于文本的编辑器[vi](http://ex-vi.sourceforge.net/)或[nano](https://www.nano-editor.org/)

6 在Dockerfile中添加一行内容，内容如下
```
FROM centos:latest
```
上面的`FROM`关键字告诉Docker基于那个镜像制作你的镜像。我们使用centos这个受长期技术的linux发行版。你也可以根据自己的习惯，选择linux的其他发行版。

7 安装`git`,`gcc`,`make`,`zlib-devel`等常用的工具或依赖包
```
RUN yum install -y git gcc make zlib-devel
```
8 下载bwa源码并编译
```
RUN git clone https://github.com/lh3/bwa.git
RUN cd bwa && make
RUN cp /bwa/bwa /opt
```
在镜像中的工作目录是`/`，进入某个目录执行完后，系统又会自动回到`/`目录下，所以如果需要进入某个目录执行某个操作，每次执行都要先cd进入目标目录。

9 指定装载镜像后，运行的软件
```
CMD /opt/bwa
```
10 检查Dockerfile的内容

你的Dockerfile的内容如下：
```
FROM centos:latest
RUN yum install -y git gcc make zlib-devel
RUN git clone https://github.com/lh3/bwa.git
RUN cd bwa && make
RUN cp /bwa/bwa /opt
CMD /opt/bwa
```
11 保存并具关闭你的Dockerfile

Dockerfile准备好后，可以开始制作你的新镜像了

>若存在编译好的可执行二进制程序，也可以在Dockerfile中使用ADD命令，直接把二进制程序拷贝到基础镜像中，生成新的镜像。Dockerfile内容如下:
```
FROM centos:latest
## bwa跟Dockerfile处于同一目录,这个命令会把当前目录的bwa，拷贝到镜像的/目录下
## 这个bwa二进制程序的编辑环境需要跟你的基础镜像一致，不然可能会无法执行
ADD bwa /
CMD /bwa
```


#### 第二步 基于Dockerfile构建镜像
1 执行`cat Dockerfile`,确定当前目录下存在Dockefile，并且其内容正确
```
$ cat Dockerfile
FROM centos:latest
RUN yum -y install git gcc make zlib-devel
RUN git clone https://github.com/lh3/bwa.git
RUN cd bwa
RUN make
RUN cp bwa /opt
CMD /opt/bwa
```
2 在终端中输入命令`docker build -t bwa .`构建你的新镜像(不要忘记末尾的 . 字符 )

至此，你的bwa docker镜像便构建完成，在终端中输入`docker images`，可以查看你所有的docker镜像，输入`docker run --rm bwa`，系统会打印出bwa的帮助信息。

### 定义ENTRYPOINT
定义ENTRYPOINT可以让用户无法通过命令`docker run -it --rm your_image bash`进入容器查看你的源代码，从而达到保护源代码的目的。

把前文Dockerfile中的`CMD /opt/bwa`替换成`ENTRYPOINT ["/opt/bwa"]`即可

### 其他制作Docker镜像的方法
#### 基于容器制作docker镜像
首先，使用`docker run -it baseimage /bin/bash`命令，进入baseimage的容器中，在容器里安装软件，然后退出。最后使用`docker commit`命令，基于容器制作镜像。

下面仍旧以bwa为例，构建Docker镜像

1 运行centos镜像，进入容器中
```
$ docker run -it centos /bin/bash
```
2 在容器中安装bwa及其所依赖的工具和包
```
# yum -y install git gcc make zlib-devel
# git clone https://github.com/lh3/bwa.git
# cd bwa
# make
# cp bwa /opt/
# exit
```
3 把容器保存成镜像
```
### 找到刚才运行的容器的id，刚才运行的为 b8ab8c44c90d
$ docker ps -a
$ docker commit b8ab8c44c90d bwa
```
docker commit 有一个-c的选项，它的值是需要在Dockerfile中值行的命令。
若你需要让你的镜像不能通过bash进入容器，则可以把上面的`docker commit`改成：
```
$ docker commit -c "ENTRYPOINT /opt/bwa"
```