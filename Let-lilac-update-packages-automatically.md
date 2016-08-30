### Who is lilac
lilac developed by [lilydjwg](https://github.com/lilydjwg) is the build bot for arch4edu.
It is forked from [the lilac for archlinuxcn](https://github.com/archlinuxcn/lilac).

lilac is acticated at 0:00 everyday. It uses nvchecker to find the packages which have new versions and updates them if they have `lilac.py`.

### How to write a lilac.py for a package

Each package should have a `lilac.py` under the folder named its package base.

This is the most simple lilac.py file, and it suits for most packages in AUR.

```
#!/usr/bin/env python3

from lilaclib import *

build_prefix = 'extra-x86_64'
pre_build = aur_pre_build
post_build = aur_post_build

if __name__ == '__main__':
  single_main()
```

Here are the explainations.

* `build_prefix` is a string. It should be a prefix of the build scripts in package `devtools` and `devtools-arch4ecu`, which means one of:
	* `extra-x86_64`: if this package is not a multilib package and all of its dependencies are in the official repositories.
	* `multilib`: if this package is a multilib package and all of its dependencies are in the official repositories.
	* `arch4edu-x86_64`: if this package is not a multilib package and some of its dependencies are in arch4edu.
	* `multilib-arch4edu`: if this package is a multilib package and some of its dependencies are in arch4edu.

**NOTE**:We don't maintain any package for i686 architecture.

* `depends` is a list. It should be the dependencies of this package in arch4edu. lilac will try to update the dependencies before update the package.

* `packages` is the list of the packages you want to build from the PKGBUILD. If it is not defined or `None`, lilac will build all packages in the PKGBUILD.

* `pre_build()` will be executed before the package is built. In usual, it uses `aur_pre_build` to obtain PKGBUILD from AUR. It also modifies the PKGBUILD after that in some cases.

* `post_build()` will be executed after the package is built successfully. In usual, it uses `aur_post_build` to delete unused file and commit the changes.

* `post_build_always(success)` will be executed after no matter the package is built successfully or not. `success` will be `True` if the package is built successfully, and `False` if not.

### How to run lilac.py

If you want to run lilac.py locally, you need to:

1. Clone lilac and download the minimal libraries for lilac
```
git clone https://github.com/archlinuxcn/lilac.git
cd lilac
wget "https://raw.githubusercontent.com/lilydjwg/winterpy/master/pylib/"{archpkg,htmlutils,mailutils,myutils,nicelogger,serializer}.py
```
2. Add lilac to your PYTHONPATH
```
export PYTHONPATH=$PYTHONPATH:/path/to/lilac
```
3. Make sure the following code has been added to the end of your `lilac.py`
```
if __name__ == '__main__'
  single_main()
```
4. Run your lilac.py
**ATTENTION: DO NOT USE `./lilacrun` OR `./lilac` UNLESS YOU FULLY UNDERSTAND HOW LILAC WORKS**

```
./lilac.py
```

### How to deploy a lilac bot

**ATTENTION: DO NOT USE `./lilacrun` OR `./lilac` UNLESS YOU FULLY UNDERSTAND HOW LILAC WORKS**

If you want to run the whole lilac program yourself, please:

* **COMMENT OUT THE LINES RELEVANT `git_push()`**
* **COMMENT OUT THE LINES RELEVANT `sendmail()`**
* **LOCALIZE THE VARABLES AT THE TOP OF `lilac`**

See also
========
* [existing `lilac.py` in arch4edu](https://github.com/arch4edu/arch4edu)
* [existing `lilac.py` in archlinuxcn](https://github.com/archlinuxcn/repo)
* [Another templates for `lilac.py`](https://github.com/archlinuxcn/lilac/tree/master/templates)
