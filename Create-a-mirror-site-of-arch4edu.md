If you would like to create a mirror site of arch4edu, you can use the following command to sync the full arch4edu repository:

```sh
rsync -rtlivH --delete-after --delay-updates --safe-links --max-delete=1000 \
rsync://mirrors.tuna.tsinghua.edu.cn/arch4edu .
```

There are some [scripts](https://gist.github.com/kescherCode/7957f487e8cd04206619fbc94ac620ea) that may help you to sync the repository, created by [@kescherCode](https://github.com/kescherCode).

Then please [create an issue](https://github.com/arch4edu/arch4edu/issues) to contact us to include your mirror site in the [wiki page](https://github.com/arch4edu/arch4edu/wiki/Add-arch4edu-to-your-Archlinux).
You need to have the following information in the issue:

* The name of the country where the mirror site is hosted.
* The name of the institution where the mirror site is hosted.
* The URL of the mirror site.
