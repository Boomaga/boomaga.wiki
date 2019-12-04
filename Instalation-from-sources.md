# Installation from sources
One simple solution is to install the program from the package for your distribution. Access the list of packages at [our site](http://www.boomaga.org/download/).

# Prerequisites
Boomaga uses CMake as its build tool, and requires following libraries:
* Qt5
* cups
* snappy
* poppler-cpp

The names of packages depend on your distributions. Here are instructions for some of the popular
distributions:

### Ubuntu / Debian
```
sudo apt-get install \
  build-essential \
  cmake \
  pkg-config \
  qtbase5-dev \
  qttools5-dev-tools \
  qttools5-dev \
  libcups2-dev \
  libpoppler-cpp-dev \
  libsnappy-dev
```

### Ubuntu (Xenial and later)
```
sudo apt-get install \
  build-essential \
  cmake \
  qtbase5-dev \
  qttools5-dev-tools \
  libcups2-dev \
  libpoppler-cpp-dev \
  libsnappy-dev
```


### Fedora
```
sudo dnf install \
  git \
  cmake \
  qt5-qtbase-devel \
  qt5-qttools-devel \
  cups-devel \
  poppler-cpp-devel \
  snappy-devel \
  selinux-policy-devel
```

### ArchLinux and Manjaro
```
sudo pacman -S \
  devtools \
  cmake \
  qt5-tools \
  cups \
  snappy \
  poppler
```

# Getting sources
You can download sources of the latest stable version here. The home codes of the version
being developed are always accessible at our page in github (https://github.com/Boomaga/boomaga). You can get them as follows:
```
git clone git://github.com/Boomaga/boomaga.git
```

# Building and installing
We use so-called out-of-source builds. They support having different builds with different configurations simultaneously as well as easily remove the build directory if something goes wrong.
So, create a directory in ~/boomaga, say _build_, and cd into it. Type
```
mkdir ~/boomaga/build
cd ~/boomaga/build
cmake ..
```
You may use alternative paths to some of the directories. Use the following options in cmake.
<table>
<tr><td>Option</td><td>Default for Linux</td><td>Description</td></tr>
<tr><td>-DCUPS_BACKEND_DIR</td><td>/usr/lib/cups/backend</td><td>Path to CUPS backends.</td></tr>
<tr><td>-DCUPS_PPD_DIR</td><td>/usr/share/ppd/boomaga</td><td>Path to CUPS PPD files.</td></tr>
<tr><td>-DDBUS_MACINE_ID_DIR</td><td>/var/lib/dbus</td><td>Path where D-Bus machine-id file is placed.</td></tr>
<tr><td>-DDBUS_SERVICE_DIR</td><td>/usr/local/share/dbus-1/services</td><td>Path to <a href=http://dbus.freedesktop.org/doc/dbus-specification.html#message-bus-starting-services>D-Bus service description files</a>.</td></tr>
</table>

_Example:_

```
cmake -DCUPS_BACKEND_DIR=/usr/local/libexec/cups/backend -DDBUS_MACINE_ID_DIR=/var/db/dbus ..
```
For building and installing please perform the following commands:
```
make && sudo make install
```

# Installing the printer
Once the program has been installed, it’s time to add the virtual printer. Please note that this has to be
done only once. You don’t have to install the printer over again when updating the program.

The best solution is to use the _scripts/installPrinter.sh_ from sources tree– just run it.
```
sudo ./installPrinter.sh
```
If you wish to install the printer on your own, select "_Local Printers: Boomaga (Virtual boomaga printer)_" in the "create printer" dialogue and indicate the type, "_Generic Virtual boomaga printer_" or, if you can’t access the previous, select the "_build/cups/boomaga.ppd_" PPD file.

# Troubleshooting

If you have some problems with Boomaga, see the [[Debugging page|Debugging]]. 

