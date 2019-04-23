* Set a package in the official Archlinux repository as an upstream
```
{'archpkg': 'pkgname'}
```

* Set a specified branch of a git repository as an upstream
```
{'github': 'username/repository', 'branch': 'beta'}
```

* Set a specified path of a git repository as an upstream
```
{'github': 'username/repository', 'path': 'path'}
```

* Set a webpage as an upstream
```
{'url': 'http://url', 'regex': 'regular-expression'}
```

* Edit PKGBUILD before building the package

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

* Obtain PKGBUILD of the package in the official Archlinux repository

```python
def pre_build():
	download_official_pkgbuild('pkgname')
```

* Add element to `arch`, `depends`, `makedepends` or any other one-line shell arrays in the PKGBUILD

```python
def pre_build():
	aur_pre_build()
	add_arch(['armv6h', 'armv7h', 'aarch64'])
	add_depends(['pkgname'])
	add_makedepends(['pkgname'])
	_add_into_array('array', ['pkgname'])
```

> Doesn't work with multi-line shell arrays.
