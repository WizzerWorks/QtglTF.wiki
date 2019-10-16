This page describes how to build and install QtCreator version 4.10 from scratch.

# Download the Source

~~~~
$ cd <workarea>
$ git clone https://github.com/qt-creator/qt-creator.git
~~~~

Where **workarea** is the directory where you will be building from.

Change the branch to version 4.10:

~~~~
$ cd qt-creator
$ git checkout -b 4.10
~~~~

# Build the Source

~~~~
$ cd <workarea>
$ mkdir qt-creator-build
$ cd qt_creator-build
$ cmake ../qt-creator
~~~~