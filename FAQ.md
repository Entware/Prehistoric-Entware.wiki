# Most Frequently Asked Questions

These FAQ are designed to provide a better understanding of Entware. It provides basic information, sometimes about fairly complex topics, and will often link to more detailed information. 
***

### Q: I read somewhere that I need to install Entware to add feature X to my router.  Do I need to rebuild anything from this Git repository? ###

**A:**
No.  Please search (google, etc) or contact the maintainers of your router's firmware for instructions on how to install and setup Entware on your router. For example, the following are some of the instructions on how to install and benefit from Entware:
Shibby TomatoUSB: https://gist.github.com/dferg/833aade513965d78b43d
AsusWRT-Merlin: https://github.com/RMerl/asuswrt-merlin/wiki/Entware

This project publishes compiled binaries for users.  This code repo is for contributors who want to improve the Entware binaries.

### Q: There is a well known Optware repo, is this another copy of Optware?

**A:**
No, currently Entware is considered to be a different project than Optware, even though there are commonality and similarities.  The main reasons that Entware got founded is:
* To make OpenWRT repo (with all its bleeding edge technologies) available for Optware users. 
* To add some kernel 2.6 features, not available for Optware (where very old toolchain gcc 4.1.1 + uClibc 0.9.28 is used). Optware is incompatible with modern software needs, such as posix_memalign\posix_fallocate\epoll and etc.
* To add [new packages](https://github.com/Entware/rtndev), which was not available before. 
* Optware feeds seem to have been abandoned as the repository (http://ipkg.nslu2-linux.org/feeds/) haven't had an update in a few years.
***

### Q: Where have all packages gone? Only a dozen seem to be available. 

**A:**
We have moved the binary packages from Googlecode to our own hosting, after running `opkg update && opkg upgrade` you will be redirected to new hosting automagically. If you don't want to run `opkg upgrade` for some reasons, please edit `/opt/etc/opkg.conf` using [this one](http://entware.wl500g.info/binaries/entware/installer/opkg.conf) as an example.

***


### Q: Which platforms are supported? 

**A:**
Two feeds are available: [entware](http://entware.wl500g.info/binaries/entware/) — for MIPSEL hard-float based devices and [mipselsf](http://entware.wl500g.info/binaries/mipselsf/) — for MIPSEL soft-float based devices. Both are MIPS R1 compatible.

Mipselsf also can be used on hard-float based platforms, as long as most well-known MIPS SoC's have no full-blown FPU unit, floating point calculations can be executed [twice faster](https://docs.google.com/spreadsheets/d/1c3KcAHD_coXIoegHghp893aKZgzRlA664N4JMFm45Go/edit#gid=1896597004) by switching to mipselsf feed. But who cares:) 

***


### Q: Where is the ARM feed? 

**A:**
There is no Entware ARM feed at all. Please use full blown Debian with it's 35000+ packages instead of using dealing with uClibc limitations and\or minimalistic package contents.  Raspberry Pi users (ARM v6 @700MHz, 512MB RAM) are using Debian, and WD My Book Live (PowerPC @800MHz, 256MB RAM) is using it as well. Note that the cheapest ARM-based Asus router is RT-N18 which has an ARM v7 @800MHz processor and 256MB of RAM. Use full-blown Linux distro.


***


### Q: My favorite  package was updated, I want the previous version back!

**A:**
There is a [huge archive](http://entware.wl500g.info/binaries/entware/archive/) of packages which you can roll back to. First, uninstall the new version of the package (duo_unix in example):
```
opkg remove duo_unix
```
Then install the previous version:
```
opkg install http://entware.wl500g.info/binaries/entware/archive/duo_unix_1.9.6-1_entware.ipk
```
To prevent upgrade the next time that _opkg upgrade_ is run, disable automatic update by:
```
opkg hold duo_unix
```
***

