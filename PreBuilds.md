# PreBuilds

## Linux

### Nightly

There are "nightly builds" available for the following distributions:
* Ubuntu: https://ci.freerdp.com/job/freerdp-nightly-binaries/
* Debian: https://ci.freerdp.com/job/freerdp-nightly-binaries/
* Fedora: https://ci.freerdp.com/job/freerdp-nightly-rpm-mock/

The nightly builds are installed into /opt/freerdp-nightly and can be installed in parallel with the distributions regular freerdp package.

### Stable

There is also a flatpak for the stable build available from flathub.org:

1. `flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`
2. `flatpak install com.freerdp.FreeRDP`

for more details see [https://flatpak.org/setup/](https://flatpak.org/setup/)


## Windows
* Nightly builds (64-bit): https://ci.freerdp.com/job/freerdp-nightly-windows/
* https://github.com/forgiare/accendino
* http://msys2.org/ has a build
* `vcpkg` does have a build template (you might need to adjust it)

## Mac
* [Homebrew](http://brew.sh/) has a formula for FreeRDP.  Just ```brew install freerdp```. If you want to build the latest FreeRDP master use the --HEAD option.  Run like ``xfreerdp ...``
* [MacPorts](https://www.macports.org/) includes freerdp as well: ```sudo port install FreeRDP```.
