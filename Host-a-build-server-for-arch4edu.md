Arch4edu employs a [distributed packaging system](https://github.com/arch4edu/cactus) based on [GitHub Actions](https://github.com/features/actions) to build all packages. So you can help to host a build server for arch4edu as a [self-hosted runner](https://docs.github.com/en/actions/hosting-your-own-runners) to build those packages which require some specific hardwares or more computing resources to compile.

The minimum requirements for hosting a build server are as follows:

* A stable and reliable internet connection.
* A minimum of 2GiB RAM.
* A minimum of 100GiB disk storage.
* Running the community edition of docker.
* Being in the `docker` group to run docker without `sudo`.

If your server meets the above requirements, please send an email to `i@jingbei.li` including:

* Your identity
	* Your name
	* The institution you come from and your position

> We would never leak your privacy information to any third-party, we ask these information only for identity verification and assigns responsibilities.

And we will reply you the token to setup the self-hosted GitHub runner.