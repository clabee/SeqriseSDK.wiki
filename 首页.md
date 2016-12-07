## 简介
为了给生物医学工作者提供专业易用的基因数据分析服务，深圳云蜂生物技术有限公司（以下简称云蜂生物）开发了Seqrise分析平台，除基本的数据存储和计算功能外，平台上部署了常用的公共数据和专业的NGS分析流程，同时提供云端协作和数据分享等功能。使用Seqrise，用户不需要购买昂贵的服务器，不需要学习编程，通过简洁易用的web界面，只需上传数据和运行分析流程两步，任何一个生物医学科研工作者就可以在Seqrise上完成一个专业的生物信息分析人员才能完成的数据分析工作。

Seqrise开放了流程开发功能，开发者可以使用Seqrise提供的流程开发SDK，在本地开发流程和测试，测试通过后，把流程上传到Seqrise上，在Seqrise上即可看到带有web操作界面的流程。

## 开发流程
开发Seqrise平台的分析流程，整个过程如下面的流程图所示
![img](https://raw.githubusercontent.com/wiki/clabee/SeqriseSDK/flowchart.png)

### 本地创建工具docker镜像
制作Docker镜像分为两步，第一步是编写Dockerfile，第二步是使用`docker build`命令，读入Dockerfile，生成Docker镜像。详细介绍，请参考[以bwa为例制作Docker镜像](https://github.com/clabee/SeqriseSDK/wiki/Docker%E4%BB%8B%E7%BB%8D#%E5%A6%82%E4%BD%95%E5%88%B6%E4%BD%9Cdocker%E9%95%9C%E5%83%8F)

### 把工具的Docker镜像推送到Seqrise Docker仓库
以CentOS 7为例，展示如何把工具推送到Seqrise Docker仓库

- 在客户端命令行终端登录root账号，在/etc/docker/certs.d目录下，创建目录 registry.seqrise.com:5000
```
# cd /etc/docker/certs.d
# mkdir registry.seqrise.com:5000
```
- 创建文件ca.crt，在里面填入公钥内容，公钥内容请从Seqrise开发者页面下获取
```
# cd registry.seqrise.com:5000
# vim ca.crt
```
- 登录 registry.seqrise.com:5000
账号是您在Seqrise上的账户名，密码是账户相应的密码。
```
# docker login registry.seqrise.com:5000
Username: clabee
Password: 
Login Succeeded
```
- 把刚才创建好的bwa上传到Seqrise Docker仓库
```
# docker tag bwa registry.seqrise.com:5000/clabee/bwa
# docker push registry.seqrise.com:5000/clabee/bwa # docker pull registry.seqrise.com:5000/clabee/bwa
```

### 在Seqrise开发者页面上填写工具信息
### 在Seqrise开发者页面上创建流程
### 添加工具到流程中
### 导出流程的workflow.json和input.json
### 下载Seqrise流程开发SDK到本地
### 调用使用SeqriseSDK开发流程
SeqriseSDK使用方法请查看[SeqriseSDK说明](https://github.com/clabee/SeqriseSDK/wiki/SeqriseSDK%E8%AF%B4%E6%98%8E)
### 修改input.json把里面的文件改成实际文件路径
### 本地测试流程
### 上传流程到Seqrise开发者页面
### 登录Seqrise测试流程