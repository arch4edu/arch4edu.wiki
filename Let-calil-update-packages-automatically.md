### Who is calil
calil is the build bot for arch4edu.
It is a variant of [lilac](https://github.com/archlinuxcn/lilac) which is the build bot for [archlinuxcn](https://github.com/archlinuxcn/repo) developed by [lilydjwg](https://github.com/lilydjwg).

calil will run at 0:10 CST everyday. It will to find the packages which have new versions and update them if they have `lilac.py`.

### How to write a `lilac.py` for a package

Each package should have a `lilac.py` under the folder named with its `pkgbase`.

This is the most simple lilac.py file, and it suits for most packages in AUR.

```python
#!/usr/bin/env python3
from lilaclib import *

maintainers = [{'github': 'your_github_id'}]
update_on = [{'aur': None}]
build_prefix = ['extra-x86_64']
pre_build = aur_pre_build
post_build = aur_post_build

if __name__ == '__main__':
    single_main(build_prefix)
```

Here are the explainations.

* `update_on` is a list of dictionaries. Each dictionary is a upstream configuration. If any upstream contains update, calil will start to build this package. Here are some examples:
	* `[{'aur': None}]`: to set the package with the folder name on AUR as a upstream. Beware some `pkgname` may not be any 
* `build_prefix` is a list of strings. Each string should be a prefix of the build scripts in [`devtools`](https://www.archlinux.org/packages/extra/any/devtools/) or [`devtools-qemu`](https://aur.archlinux.org/packages/devtools-qemu), which means one of:
	* `extra-x86_64`: to build a package with `x86_64` or `any` architecture and having no dependency in `[multilib]`.
	* `multilib`: to build a package with `x86_64` architecture and having dependency in `[multilib]`.
	* `extra-armv6h`: to build a package with `armv6h` architecture by `qemu`.
	* `extra-armv7h`: to build a package with `armv7h` architecture by `qemu`.
	* `extra-aarch64`: to build a package with `aarch64` architecture by `qemu`.
**NOTE**: There are also `arch4edu-x86_64-build` and `multilib-arch4edu-build` in [`devtools-arch4edu`]('https://github.com/arch4edu/devtools-arch4edu'). But don't use them here.

* `repo_depends` is a list of strings. Each string should be the dependencies of this package in arch4edu. calil will try to update the dependencies before update the package.

* `packages` is the list of the packages you want to build from the PKGBUILD. If it is not defined or `None`, calil will build all packages in the PKGBUILD.

* `pre_build()` will be executed before the package is built. In usual, it uses `aur_pre_build` to obtain PKGBUILD from AUR. It also modifies the PKGBUILD after that in some cases.

* `post_build()` will be executed after the package is built successfully. In usual, it uses `aur_post_build` to delete unused file and commit the changes.

* `post_build_always(success)` will be executed after no matter the package is built successfully or not. `success` will be `True` if the package is built successfully, and `False` if not.

### How to run lilac.py

If you want to run lilac.py locally, you need to:

1. Add lilac to your PYTHONPATH
```
export PYTHONPATH=$PYTHONPATH:/path/to/lilac:/path/to/lilac/vendor
```
2. Make sure the following code has been added to the end of your `lilac.py`
```
if __name__ == '__main__'
    single_main(build_prefix)
```
3. Run your lilac.py
```
./lilac.py
```
**ATTENTION: DO NOT RUN `./lilac` UNLESS YOU FULLY UNDERSTAND HOW LILAC WORKS**  

### How to deploy a lilac bot
If you want to run the whole lilac program yourself, please:

1. **GENERATE YOUR OWN CONFIGURATION BY `cp config.ini.sample config.ini` AND LOCALIZE IT**
2. **SET `git_push = no` IN YOUR `config.ini`**
3. **SET `send_email = no` IN YOUR `config.ini`**

See also
========
* [existing `lilac.py` in arch4edu](https://github.com/arch4edu/arch4edu)
* [existing `lilac.py` in archlinuxcn](https://github.com/archlinuxcn/repo)
* [Other templates for `lilac.py`](https://github.com/archlinuxcn/lilac/tree/master/templates)
