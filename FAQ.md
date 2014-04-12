# Most Frequently Asked Questions

These FAQ are designed to provide a better understanding of Entware. It provides basic information, sometimes about fairly complex topics, and will often link to more detailed information. 
***

**Q:**
There is a well known Optware repo, is this an another copy of Optware?

**A:**
We started Entware for several reasons, mainly:
* To make OpenWRT repo (with all its bleeding edge technologies) available for Optware users. 
* To add some kernel 2.6 features, not available for Optware (where very old toolchain gcc 4.1.1 + uClibc 0.9.28 is used). Optware is incompatible with modern software needs, such as posix_memalign\posix_fallocate\epoll and etc.
* To add [new packages](https://github.com/Entware/rtndev), which was not available before. 

***

**Q:**
Where is all packages gone? Only a dozen is available. 

**A:**
We has moved binary packages from Googlecode to our own hosting, after running `opkg update && opkg upgrade` you will be redirected to new hosting automagically. If you don't wan to run `opkg upgrade` for some reasons, please edit `/opt/etc/opkg.conf` using [this one](http://entware.wl500g.info/binaries/entware/installer/opkg.conf) as an example.
***

