Arch4edu employs a distributed packaging system based on [GitHub Actions](https://github.com/features/actions) to build all packages. So you can help to host a build server for arch4edu as a [self-hosted runner](https://docs.github.com/en/actions/hosting-your-own-runners) to build those packages which require some specific hardwares or more computing resources to compile.

The minimal requirements for hosting a build server is:

* Has stable and good internet connection.
* Run the community edition of docker.
* Be in the docker group to run docker without sudo.
* Has a folder at `/build` with at least 100GiB space to storage the temporary files.

If your server meets the above requirements, please send an email to `i@jingbei.li` including:

* Your identity
	* Your name
	* The institution you come from and your position

> We would never leak your privacy information to any third-party, we ask these information only for identity verification and assigns responsibilities.

And we will reply you the token to setup the self-hosted GitHub runner.