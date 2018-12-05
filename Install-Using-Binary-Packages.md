There are currently binary packages to facilitate the installation in the
following distribution/releases:

- Ubuntu bionic (18.04)
- Fedora 27
- Fedora 28
- CentOS 7<sup>*</sup>

If using Ubuntu bionic, you can install the packages by running:

```
add-apt-repository ppa:blockstream/satellite
apt-get update
apt-get install satellite
```

This should install all dependencies, including GNU Radio and GrOsmoSDR. In case
the `add-apt-repository` command is not available in your system, you will need
to run `apt install software-properties-common`.

If using Fedora 27, 28 or CentOS 7, run:

```
dnf copr enable blockstream/satellite
dnf install satellite
```

Alternatively, if using `yum` instead of `dnf`, run:

```
yum copr enable blockstream/satellite
yum install satellite
```

If the command `copr enable` is not available, you need to install either
`dnf-plugins-core` or `yum-plugin-copr`.

> <sup>*</sup>Note regarding CentOS 7: at the moment, the binary package for
> this distribution/release installs solely the console-only receiver
> applications. It does not install the applications that feature a GUI, due to
> dependency issues.
