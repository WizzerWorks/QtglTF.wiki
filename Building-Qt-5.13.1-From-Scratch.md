This page describes how to build and install Qt 5.13.1 from scratch. These instructions are for the Ubuntu 18.04 LTS 64-bit platform.

# Why do I want to do this?

Using the online installer to install Qt 5.13.1 makes it difficult to construct a Qt build environment that works well with the **QTDIR** environment variable used to build Qt applications. It is unclear what directory QTDIR is supposed to reference when the online installer is used. Building the source from scratch makes it easier to control how and where Qt 5.13.1 is installed.

# Resources 

* [Qt for X11 Requirements](https://doc-snapshots.qt.io/qt5-5.13/linux-requirements.html)
* [Qt for Linux/X11 - Building from Source](https://doc-snapshots.qt.io/qt5-5.13/linux-building.html)

# Dependencies

Install the following Linux packages:

~~~~
$ sudo apt-get install libfontconfig1-dev libfreetype6-dev libx11-dev libxext-dev libxfixes-dev libxi-dev libxrender-dev libxcb1-dev libx11-xcb-dev libxcb-glx0-dev libxkbcommon-x11-dev
~~~~

# Download Source

Download the Qt 5.13.1 source, _qt-everywhere-src-5.13.1.tar.xz_, from [Qt Downloads](https://download.qt.io/archive/qt/5.13/5.13.1/single/).

# Extract Package

The downloaded package is in the **xz** format, a lossless data compression tool. To extract the contents, do the following:

~~~~
$ xz -d qt-everywhere-src-5.13.1.tar.xz
~~~~~

This will leave the uncompressed tarball, _qt-everywhere-src-5.13.1.tar_. Use **tar** to finish unpacking the source:

~~~~
$ tar -xvf qt-everywhere-src-5.13.1.tar
~~~~

# Configure the Source

~~~~
$ cd qt-everywhere-src-5.13.1
$ ./configure
~~~~

When asked which Qt Edition to use, select the Open Source Edition:

~~~~
Which edition of Qt do you want to use? o
~~~~

When asked to accept the terms of the license, select yes:

~~~~
Do you accept the terms of either license? y
~~~~

> **Note:** Later, if you need to reconfigure and rebuild Qt from the same location, ensure that all traces of the previous configuration are removed. To do so, from the build directory, type _make confclean_ before running configure again.

# Build the Source

To build the source, simply type:

~~~~
$ make
~~~~

# Install Qt 5.13.1

To install the build artifacts, use:

~~~~
$ sudo make install
~~~~

Qt will be installed into '/usr/local/Qt-5.13.1'.

# Set Environment Variables

Update your PATH to reference the installed Qt tools:

~~~~
PATH=/usr/local/Qt-5.13.1/bin:$PATH
export PATH
~~~~

# Build the Documentation

To build the documentation, use:

~~~~
$ make docs
~~~~
