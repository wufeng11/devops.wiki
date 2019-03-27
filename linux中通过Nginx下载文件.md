## 现在分布式架构日趋成熟，传统传统企业也走上了容器化得道路。说白了docker就是操作系统上的应用隔离，将不同的功能模块拆分，打成不同的镜像，达到应用隔离，将环境依赖控制在容器内，保证了操作系统的纯净性。

## 既然用到了docker，那么今天就讲一下如何利用nginx容器来下载文件
## 实验准备：
1、Centos7.4虚拟机# 一台
2、安装docker
3、nginx镜像

[root@VM_1_64_centos ~]# docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
docker.io/nginx     latest              2bcb04bdb83f        15 hours ago        109 MB

## 实验步骤
1、先新建一个目录，将要下载的文件拷贝到该目录下
[root@VM_1_64_centos ~]# mkdir /opt/test
1. 