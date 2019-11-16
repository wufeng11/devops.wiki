# 环境准备
1. Centos7.7  2C4G 服务器一台
新建文件夹/home/mypackages

2. nginx源码包（下载稳定版）：
http://nginx.org/en/download.html

3. nginx依赖包：
cpp-4.8.5-39.el7.x86_64.rpm
e2fsprogs-1.42.9-16.el7.x86_64.rpm
e2fsprogs-libs-1.42.9-16.el7.x86_64.rpm
gcc-4.8.5-39.el7.x86_64.rpm
gcc-c++-4.8.5-39.el7.x86_64.rpm
keyutils-libs-devel-1.5.8-3.el7.x86_64.rpm
krb5-devel-1.15.1-37.el7_7.2.x86_64.rpm
krb5-libs-1.15.1-37.el7_7.2.x86_64.rpm
libcom_err-1.42.9-16.el7.x86_64.rpm
libcom_err-devel-1.42.9-16.el7.x86_64.rpm
libgcc-4.8.5-39.el7.x86_64.rpm
libgomp-4.8.5-39.el7.x86_64.rpm
libkadm5-1.15.1-37.el7_7.2.x86_64.rpm
libselinux-2.5-14.1.el7.x86_64.rpm
libselinux-devel-2.5-14.1.el7.x86_64.rpm
libselinux-python-2.5-14.1.el7.x86_64.rpm
libselinux-utils-2.5-14.1.el7.x86_64.rpm
libsepol-2.5-10.el7.x86_64.rpm
libsepol-devel-2.5-10.el7.x86_64.rpm
libss-1.42.9-16.el7.x86_64.rpm
libstdc++-4.8.5-39.el7.x86_64.rpm
libstdc++-devel-4.8.5-39.el7.x86_64.rpm
libverto-devel-0.2.5-4.el7.x86_64.rpm
openssl-1.0.2k-19.el7.x86_64.rpm
openssl-devel-1.0.2k-19.el7.x86_64.rpm
openssl-libs-1.0.2k-19.el7.x86_64.rpm
pcre-devel-8.32-17.el7.x86_64.rpm
zlib-1.2.7-18.el7.x86_64.rpm
zlib-devel-1.2.7-18.el7.x86_64.rpm

4. 下载方式：
yum install --downloadonly --downloaddir=/home/mypackages/ gcc-c++
yum install --downloadonly --downloaddir=/home/mypackages/ pcre pcre-devel4
yum install --downloadonly --downloaddir=/home/mypackages/ zlib zlib-devel
yum install --downloadonly --downloaddir=/home/mypackages/ openssl openssl-devel


# 部署步骤
1. 查看文件依赖是否到位
cd /home/mypackages/
ls
[root@deploy mypackages]# ls
cpp-4.8.5-39.el7.x86_64.rpm                 libgomp-4.8.5-39.el7.x86_64.rpm            libverto-devel-0.2.5-4.el7.x86_64.rpm
e2fsprogs-1.42.9-16.el7.x86_64.rpm          libkadm5-1.15.1-37.el7_7.2.x86_64.rpm      nginx
e2fsprogs-libs-1.42.9-16.el7.x86_64.rpm     libselinux-2.5-14.1.el7.x86_64.rpm         nginx安装命令.txt
gcc-4.8.5-39.el7.x86_64.rpm                 libselinux-devel-2.5-14.1.el7.x86_64.rpm   openssl-1.0.2k-19.el7.x86_64.rpm
gcc-c++-4.8.5-39.el7.x86_64.rpm             libselinux-python-2.5-14.1.el7.x86_64.rpm  openssl-devel-1.0.2k-19.el7.x86_64.rpm
keyutils-libs-devel-1.5.8-3.el7.x86_64.rpm  libselinux-utils-2.5-14.1.el7.x86_64.rpm   openssl-libs-1.0.2k-19.el7.x86_64.rpm
krb5-devel-1.15.1-37.el7_7.2.x86_64.rpm     libsepol-2.5-10.el7.x86_64.rpm             pcre-devel-8.32-17.el7.x86_64.rpm
krb5-libs-1.15.1-37.el7_7.2.x86_64.rpm      libsepol-devel-2.5-10.el7.x86_64.rpm       zlib-1.2.7-18.el7.x86_64.rpm
libcom_err-1.42.9-16.el7.x86_64.rpm         libss-1.42.9-16.el7.x86_64.rpm             zlib-devel-1.2.7-18.el7.x86_64.rpm
libcom_err-devel-1.42.9-16.el7.x86_64.rpm   libstdc++-4.8.5-39.el7.x86_64.rpm
libgcc-4.8.5-39.el7.x86_64.rpm              libstdc++-devel-4.8.5-39.el7.x86_64.rpm



