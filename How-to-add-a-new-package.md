# How to add a new package

First, prepare a standard linux environment, on Debian based distro install following packages:
```
$ sudo apt-get install autoconf automake bash bison bzip2 cvs diffutils file flex g++ \
gawk gettext git-core gperf groff-base libexpat1-dev libncurses-dev libssl-dev libtool \
libslang2 libxml-parser-perl make patch perl python ruby sed shtool subversion tar \
texinfo unzip zlib1g zlib1g-dev

```
On a amd64 platform `gcc-multilib` package is also needed. Then copy this project and prepare Buildroot environment:
```
git clone https://github.com/Entware/entware.git
cd entware
make
```
The full OpenWRT Buildroot environment will be prepared with necessary fixes. From no on, please refer [OpenWRT Buildroot documentation](http://wiki.openwrt.org/about/toolchain).