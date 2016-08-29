1. Please select a mirror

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

> * `<the mirror site you choose>` should be replace with an URL from above.
> * `SigLevel = Optional TrustedAll` will be removed when we have an Archlinux Trusted User.
