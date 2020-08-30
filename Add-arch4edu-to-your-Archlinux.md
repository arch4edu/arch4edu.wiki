1. Please select a mirror site of arch4edu from the [mirrorlist](https://github.com/arch4edu/mirrorlist/blob/master/mirrorlist.arch4edu).

2. Import GPG key or install the `arch4edu-keyring` package from [AUR](https://aur.archlinux.org/packages/arch4edu-keyring).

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

> `<the mirror site you choose>` should be replace with the mirror site's URL.

4. [**Recommended**] Please also install `pkgstats` to help us learn the trends of the packages we maintaining.
```
$ pacman -S pkgstats
```