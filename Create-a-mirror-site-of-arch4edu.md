If you would like to create a mirror site of arch4edu, you can use the following command to sync the full arch4edu repository:

```sh
rsync -rtlivH --delete-after --delay-updates --safe-links --max-delete=1000 \
rsync://mirrors.tuna.tsinghua.edu.cn/arch4edu .
```

For file systems that don't support symlink:

```sh
rsync -rtlivH --delete-after --delay-updates --safe-links --max-delete=1000 --exclude any \
rsync://mirrors.tuna.tsinghua.edu.cn/arch4edu .
```

There are also some [scripts by kescherCode](https://gist.github.com/kescherCode/7957f487e8cd04206619fbc94ac620ea) to synchronize the repository.

Then please [create a pull request](https://github.com/arch4edu/mirrorlist/pulls) to include your mirror site in the mirrorlist.
