Now arch4edu let [lilac](https://github.com/arch4edu/lilac) to build package automatically.

So if you want to add a package to arch4edu, please:
1. Clone the repository from github
```
git clone git@github.com:arch4edu/arch4edu
```
1. [Setup the version source of this package in nvchecker.ini](Use-nvchecker-to-check-new-version)
	* Track from AUR
```
[pkgname]
aur=
```
	* Track from github
```
[pkgname]
github=username/repository
```
2. Create lilac.py for this package
3. Commit these with message `addpkg: pkgname`
4. 
