1. Please select a mirror site of arch4edu.
	* China
		* Tsinghua University (Source)   
`https://mirrors.tuna.tsinghua.edu.cn/arch4edu/$arch`
		* Nanjing University  
`https://mirrors.nju.edu.cn/arch4edu/$arch`
		* Yunnan University  
`https://mirrors.ynuosa.org/arch4edu/$arch`

2. Import GPG key

```sh
$ pacman-key --recv-keys 7931B6D628C8D3BA
$ pacman-key --finger 7931B6D628C8D3BA
$ pacman-key --lsign-key 7931B6D628C8D3BA
```

3. Then add

```
[arch4edu]
Server = <the mirror site you choose>
```
to your `/etc/pacman.conf`.

[**Not recommended**] Skip importing GPG key and add
```
[arch4edu]
SigLevel = Never
Server = <the mirror site you choose>
```
to your `/etc/pacman.conf`.

> * `<the mirror site you choose>` should be replace with the mirror site's URL.
> * `SigLevel = Never` will be removed when we have an Archlinux Trusted User.

4. [**Recommended**] Please also install `pkgstats` to help us learn the trends of the packages we maintaining.
```
$ pacman -S pkgstats
```