This page describes how to build Quarter for the Ubuntu 18.04 LTS 64-bit platform. Quarter is the Coin GUI binding for Qt.

# Resources

* Quarter Github: https://bitbucket.org/Coin3D/quarter/src/default
* Coin Github: https://bitbucket.org/Coin3D/coin/wiki/Home

# Dependencies

Mercurial is required to download the Quarter source.

~~~~
$ sudo apt-get install mercurial
~~~~

# Download Source

Download the source by using:

~~~~
hg clone https://bitbucket.org/Coin3D/quarter quarter
~~~~

# Build Source

~~~~
$ cmake -Hquarter -Bquarter_build -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release
$ make
~~~~

# Install Quarter

To install Quarter, do the following:

~~~~
$ sudo make install
~~~~