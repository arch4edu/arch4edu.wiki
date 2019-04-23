Now arch4edu lets [calil](https://github.com/calilbot) to build package automatically.

### Who is calil
calil is the build bot for arch4edu.
It is a variant of [lilac](https://github.com/archlinuxcn/lilac) which is the build bot for [archlinuxcn](https://github.com/archlinuxcn/repo) developed by [lilydjwg](https://github.com/lilydjwg).

calil will run at 0:10 CST everyday. It will to find the packages which have new versions and update them if they have `lilac.py`.

### How to added a package

If you want to add a package to arch4edu, please:

1. Create a folder under the top of the arch4edu repository. In most cases, it should be named with the `pkgbase` of this package.
2. Write a `lilac.py` in this folder.
3. Commit these changes with message `added $pkgbase for $arch`.

### How to write a `lilac.py` for a package

This is a simple example for `lilac.py`, and it suits most packages in AUR.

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

Here are the explanations.

* `maintainers` is a list of maintainer configurations. You can use:
	* `{'github': 'your_github_id'}`: to recieve the build logs with your public email address on Github.
	* `{'github': 'your_github_id', 'email': 'Your Name <email@exmaple.com>'}`: to receive the build logs with any email you want.
* `update_on` is a list of upstream configurations. If any upstream contains update, calil will start to build this package. The configurations will be converted and forwarded to [`nvchecker`](https://github.com/lilydjwg/nvchecker) so any `nvchecker` compatible configuration can be used here. Here are some commonly used upstreams:
	* `{'aur': None}`: to set the package with the folder name on AUR as a upstream. For the packages which have multiple `pkgname`s but none of them is equal to `pkgbase`, you need to change `None` to one of those `pkgname`s.
	* `{'github': 'username/repository'}`: to set a Github repository as a upstream.
	* `{'alias': 'python'}`: to set `python` in the official repository as a upstream. This is a short alias of `{'archpkg': 'python', 'from_pattern': "'^(\d+\.\d+)\..*'", 'to_pattern': '\1'}` and will only be triggered when there is a major update of `python`. All aliases are listed in [here](https://github.com/archlinuxcn/lilac/blob/master/lilac2/aliases.yaml).

> More upstream examples can be found in [`Tips and tricks`](https://github.com/arch4edu/arch4edu/wiki/Tricks-and-tips) and [`nvchecker`](https://github.com/lilydjwg/nvchecker).

* `build_prefix` is a list of strings. Each string should be a prefix of the build scripts in [`devtools`](https://www.archlinux.org/packages/extra/any/devtools/) or [`devtools-qemu`](https://aur.archlinux.org/packages/devtools-qemu), which means one of:
	* `extra-x86_64`: to build a package with `x86_64` or `any` architecture and having no dependency in `[multilib]`.
	* `multilib`: to build a package with `x86_64` architecture and having dependencies in `[multilib]`.
	* `extra-armv6h`: to build a package with `armv6h` architecture by `qemu`.
	* `extra-armv7h`: to build a package with `armv7h` architecture by `qemu`.
	* `extra-aarch64`: to build a package with `aarch64` architecture by `qemu`.
	* `arch4edu-x86_64`: to build a package with `x86_64` or `any` architecture, having no dependency in `[multilib]`, but having dependency in the arch4edu private repository.
	* `multilib-arch4edu`: to build a package with `x86_64` or `any` architecture, having dependency in `[multilib]`, and having dependency in the arch4edu private repository.

> About the arch4edu private repository: the `arch4edu-x86_64-build` on build machine is not as same as the one in the public `devtools-arch4edu`. It will also use a private repository that only the build machine can access to build packages. `cudnn` and `nccl` are used to be in the private repository when they are not redistributable and can only be downloaded from `developer.nvidia.com` with personal account. Now they are removed since `cudnn` and `nccl` are already provided by `[community]`.

* `repo_depends` is a list of dependency configurations. calil will try to update the dependencies before update the package. Only the dependencies in arch4edu need to be configured here. Each configuration should be one of:
	* `pkgbase`: to set the package named `pkgbase` in the folder `pkgbase` as a dependency.
	* `(pkgbase, pkgname)`: to set the package named `pkgname` in the folder `pkgbase` as a dependency.

* `time_limit_hours` is the time limit for all build scripts. By default it is `1` which means one hour.

* `packages` is the list of the packages you want to build. If it is not defined or `None`, calil will build all packages.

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

> For now, `repo_depends` does't work in `single_main`. You can use `single_main('arch4edu-x86_64')` or set `makechrootpkg_args` in `lilac.py`.


**ATTENTION: DO NOT RUN `./lilac` UNLESS YOU FULLY UNDERSTAND HOW LILAC WORKS**  

### How to deploy a lilac bot
If you want to run the whole lilac program yourself, please:

1. **GENERATE YOUR OWN CONFIGURATION BY `cp config.ini.sample config.ini` AND LOCALIZE IT.**
2. **SET `git_push = no` IN YOUR `config.ini`.**
3. **SET `send_email = no` IN YOUR `config.ini`.**

See also
========
* [existing `lilac.py` in arch4edu](https://github.com/arch4edu/arch4edu)
* [existing `lilac.py` in archlinuxcn](https://github.com/archlinuxcn/repo/tree/master/archlinuxcn)
* [Other templates of `lilac.py`](https://github.com/archlinuxcn/lilac/tree/master/templates)
