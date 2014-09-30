# Most Frequently Asked Questions

These FAQ are designed to provide a better understanding of Entware. It provides basic information, sometimes about fairly complex topics, and will often link to more detailed information. 
***

### Q: There is a well known Optware repo, is this an another copy of Optware?

**A:**
We started Entware for several reasons, mainly:
* To make OpenWRT repo (with all its bleeding edge technologies) available for Optware users. 
* To add some kernel 2.6 features, not available for Optware (where very old toolchain gcc 4.1.1 + uClibc 0.9.28 is used). Optware is incompatible with modern software needs, such as posix_memalign\posix_fallocate\epoll and etc.
* To add [new packages](https://github.com/Entware/rtndev), which was not available before. 

***

### Q: Where is all packages gone? Only a dozen are available. 

**A:**
We has moved binary packages from Googlecode to our own hosting, after running `opkg update && opkg upgrade` you will be redirected to new hosting automagically. If you don't wan to run `opkg upgrade` for some reasons, please edit `/opt/etc/opkg.conf` using [this one](http://entware.wl500g.info/binaries/entware/installer/opkg.conf) as an example.

***


### Q: Which platforms are supported? 

**A:**
Two feeds are available: [entware](http://entware.wl500g.info/binaries/entware/) — for MIPSEL hard-float based devices and [mipselsf](http://entware.wl500g.info/binaries/mipselsf/) — for MIPSEL soft-float based devices. Both are MIPS R1 compatible.

Mipselsf also can be used on hard-float based platforms, as long as most well known MIPS SoC's has no full-blown FPU unit, floating point calculations can be executed [twice faster](https://docs.google.com/spreadsheets/d/1c3KcAHD_coXIoegHghp893aKZgzRlA664N4JMFm45Go/edit#gid=1896597004) by switching to mipselsf feed. But who cares:) 

***


### Q: Where is ARM feed? 

**A:**
No ARM feed at all. Please, leave behind all uClibc limitation and\or minimalistic packages content, use full blown Debian with it's 35000+ packages. Raspberry Pi users (single core ARM v6 @700MHz, 512MB RAM) using Debian, WD My Book Live (single core PowerPC @800MHz, 256MB RAM) using it. The cheapest of ARM-based Asus RT-N18 got dual-core ARM v7 @800MHz and 256MB RAM. Use Debian. 


***


### Q: My favorite  package was updated, I want previous version back!

**A:**
There is a [huge archive](http://entware.wl500g.info/binaries/entware/archive/) of packages which ever been created. Uninstall new package (duo_unix in example):
```
opkg remove duo_unix
```
Install previous version:
```
opkg install http://entware.wl500g.info/binaries/entware/archive/duo_unix_1.9.6-1_entware.ipk
```
Disable automatic update by:
```
opkg hold duo_unix
```
***

