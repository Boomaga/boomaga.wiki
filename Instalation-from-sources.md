# Installation from sources
One simple solution is to install the program from the package for your distribution. Access the list of packages at our site.

# Prerequisites
Should you wish to build the program from the sources, you would need header files for:
* Qt4 or Qt5
* cups
* snappy
* poppler (with private headers, for example _poppler/PDFDoc.h_)
* poppler-cpp

The names of packages depend on your distributions. Here are instructions for some of the popular
distributions:
### Ubuntu for Qt4
```
sudo apt-get install \
  libqt4-dev \
  libcups2-dev \
  libpoppler-dev \ 
  libpoppler-cpp-dev \
  libpoppler-private-dev \
  libsnappy-dev
```

### Ubuntu for Qt5
```
sudo apt-get install \
  qtbase5-dev \
  qttools5-dev-tools \
  libcups2-dev \
  libpoppler-dev \ 
  libpoppler-cpp-dev \
  libpoppler-private-dev \
  libsnappy-dev
```

### Fedora for Qt4
```
sudo dnf install \
  qt-devel \
  cups-devel \
  poppler-devel \
  poppler-cpp-devel \
  snappy-devel
```


### Fedora for Qt5
```
sudo dnf install \
  qt5-qtbase-devel \
  qt5-qttools-devel \
  cups-devel \
  poppler-devel \
  poppler-cpp-devel \
  snappy-devel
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

If you wish to install the printer on your own, select "_Local Printers: Boomaga (Virtual boomaga printer)_" in the "create printer" dialogue and indicate the type, "_Generic Virtual boomaga printer_" or, if you can’t access the previous, select the "_build/cups/boomaga.ppd_" PPD file.