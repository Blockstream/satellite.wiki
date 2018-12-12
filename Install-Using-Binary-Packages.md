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

If using Fedora 27 or 28, run:

```
dnf copr enable blockstream/satellite
dnf install satellite
```

If the command `copr enable` is not available, you will need to install
`dnf-plugins-core`.

Lastly, if using CentOS 7, assuming you have EPEL package installed, run:

```
yum copr enable blockstream/satellite
yum install satellite
```

Similarly, if `copr enable` is not available in your system, you need to install
`yum-plugin-copr`.

Note that, if you don't have the EPEL package (or another source) installed in
your CentOS 7 system, the above won't find the `gnuradio` and `gr-osmosdr`
dependencies and consequently will fail. You can install EPEL using:

```
yum install epel-release
```

> <sup>*</sup>Note regarding CentOS 7: at the moment, the binary package for
> this distribution/release installs solely the console-only receiver
> applications. It does not install the applications that feature a GUI, due to
> missing dependencies.
