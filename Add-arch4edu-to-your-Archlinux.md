1. Please select a mirror site.
	* China
		* Tsinghua University   
http://mirrors.tuna.tsinghua.edu.cn/arch4edu

2. Add
```
[arch4edu]
SigLevel = Optional TrustedAll
Server = <the mirror site you choose>
```
to your `/etc/pacman.conf`.

> * `<the mirror site you choose>` should be replace with the mirror site's URL.
> * `SigLevel = Optional TrustedAll` will be removed when we have an Archlinux Trusted User.
