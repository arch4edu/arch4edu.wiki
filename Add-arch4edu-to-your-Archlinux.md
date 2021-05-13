1. Please select a mirror site of arch4edu from the [mirrorlist](https://github.com/arch4edu/mirrorlist/blob/master/mirrorlist.arch4edu).

2. Import GPG key from GPG servers.

```sh
$ pacman-key --recv-keys 7931B6D628C8D3BA
$ pacman-key --finger 7931B6D628C8D3BA
$ pacman-key --lsign-key 7931B6D628C8D3BA
```
Or import the key by installing the `devtools-arch4edu` package. Please make sure that the hashsum is correct.

```
$ curl -O https://mirrors.tuna.tsinghua.edu.cn/arch4edu/any/arch4edu-keyring-20200805-2-any.pkg.tar.zst
$ sha256sum arch4edu-keyring-20200805-2-any.pkg.tar.zst
9c04c59488a16d68265e251cc0eb0588666e53c1e5a3d8177306c5f1e446c0de  arch4edu-keyring-20200805-2-any.pkg.tar.zst
$ pacman -U arch4edu-keyring-20200805-2-any.pkg.tar.zst
```

3. Then add

```
[arch4edu]
Server = <the mirror site you choose>
```
to your `/etc/pacman.conf`.

4. [**Recommended**] Please also install `pkgstats` to help us learn the trends of the packages we maintaining.
```
$ pacman -S pkgstats
```