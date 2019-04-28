#### Set a package in the official Archlinux repository as an upstream
```
{'archpkg': 'pkgname'}
```

#### Set a specified branch of a git repository as an upstream
```
{'github': 'username/repository', 'branch': 'beta'}
```

#### Set a specified path of a git repository as an upstream
```
{'github': 'username/repository', 'path': 'path'}
```

#### Set a webpage as an upstream
```
{'url': 'https://example.com', 'regex': 'regular-expression'}
```

#### Edit PKGBUILD before building the package

```python
def pre_build():
	aur_pre_build()
	for line in edit_file('PKGBUILD'):
		if 'pattern1' in line:
			print('the line inserted before this line')
			print(line.replace('pattern1','pattern2'))
			print('the line appended after this line')
		elif 'delete this line' in line:
			continue
		else:
			print(line)
```

#### Obtain PKGBUILD of the package in the official Archlinux repository

```python
def pre_build():
	download_official_pkgbuild('pkgname')
```

#### Add element to `arch`, `depends`, `makedepends` or any other one-line shell arrays in the PKGBUILD

```python
def pre_build():
	aur_pre_build()
	add_arch(['armv6h', 'armv7h', 'aarch64'])
	add_depends(['pkgname'])
	add_makedepends(['pkgname'])
	_add_into_array('array', ['pkgname'])
```

> Doesn't work with multi-line shell arrays.

#### Run shell command in `lilac.py`

```python
run_cmd(['wget', '-O', '-', 'https://github.com/arch4edu/arch4edu'])
```

#### Add parameters to the build script
In `lilac.py`, you can use:
* `build_args` to set the parameters for `archbuild` scripts like `extra-x86_64-build`
* `makechrootpkg_args` to set the parameters for `makechrootpkg`
* `makepkg_args` to set the parameters for `makepkg`

#### Need more disk space to build the package

Currently the build machine is using an SSD with about 90 GB free space to build the packages.  
If you need more disk space, you can use a HDD with about 900 GB free space by setting
```python
build_args = ['-r', os.path.expanduser('~/.lilac/archbuild')]
```
in `lilac.py`.

#### Get network issues when downloading sources.

You can try set `http_proxy` and `https_proxy` to `127.0.0.1:8123` in `lilac.py`. Please remember to unset them in `post_build_always()`
