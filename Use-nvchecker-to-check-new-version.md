### What's nvchecker

[nvchecker](https://github.com/lilydjwg/nvchecker) developed by [lilydjwg](https://github.com/lilydjwg), is an easy-to-use tool to check if a new version of software has been released. Now [calil](https://github.com/calilbot) is using nvchecker to check new versions for all packages.

### Basic usage to setup the version source of a package

The configuration file, [nvchecker.ini](https://github.com/arch4edu/arch4edu/blob/master/nvchecker.ini), listing version sources for repo packages.

If you want to add a new package, please specific its version source under your session in `nvchecker.ini`.

* Track from AUR
```
# Your Name <your@email> {{{1
[pkgname]
aur=
```

> `{{{1` is for vim, so that vim will fold configurations by name

* Track from github
```
[pkgname]
github=username/repository
```

### See also
* [examples in arch4edu](https://github.com/arch4edu/arch4edu/blob/master/nvchecker.ini)
* [examples in archlinuxcn](https://github.com/archlinuxcn/repo/blob/master/nvchecker.ini)
* [wikipage at archlinuxcn](https://github.com/archlinuxcn/repo/wiki/use-nvchecker-to-check-new-version)
* [nvchecker's documentation](https://github.com/lilydjwg/nvchecker/blob/master/README.rst)
