### nvchecker

* Track from a package in the official Archlinux repository
```
[pkgname]
archpkg=official-package
```

* Track from a specified branch of a git repository
```
[pkgname]
github=username/repository
branch=beta
```

* Track from a webpage
```
[pkgname]
url=http://url
regex=regular-expression
```

### lilac.py

* Edit PKGBUILD before building the package
```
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
```
def pre_build():
	download_official_pkgbuild('pkgname')
```
