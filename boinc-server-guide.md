# Introduction

We have successfully created Boinc servers on Debian/Ubuntu and openSUSE machines, both physical and virtual.  The Debian builds were typically for test or temporary servers.  The openSUSE build details the necessary steps we used to get Boinc running on our publicly-facing production server.  Both sets of
installation instructions advocate installing from source; we have had mixed results with the `boinc-server-maker` package, and it makes recompiling several boinc-related tools difficult or impossible without also downloading the source.

# Basic Server Setup
## Debian
### User Setup
For all of our builds, we’ve made a user named `boincadm`. If using an existing server, creating a new user is probably best. Either way, create your user and add that group to the `www-data` group.

    sudo adduser --system --group boincadm
    sudo usermod -aG boincadm www-data

### Install necessary packages

The big things you need are all things related to:

-   C/C++, python2
-   Web server with php
-   MySQL and addons for php and python

On Debian, the complete list of packages we needed is as follows:

    sudo apt-get install git vim zip m4 libtool autoconf automake \
                         gcc pkg-config python2.7 mysql apache2 \
                         php5 php5-cli php5-gd php5-mysql \
                         libcurl4-openssl-dev openssl \
                         libapache2-mod-php5 python-mysqldb \
                         libssl-dev dh-autoreconf libmysqld-dev \
                         libmysql++-dev libmysql++3 mysql-server \
                         libmysqlclient-dev freeglut3-dev


We have found that for Debian/Ubuntu (unlike for openSUSE), all of the required libraries can be installed easily via `apt-get`. A couple of the libmysql packages aren't necessarily needed, but we found it easier to install all of them. Ensure that the `-dev` versions of the `openssl`, `GLU`, and `mysql` packages are installed; for `mysql`, get the `-dev` packages in addition to `mysql-server`, etc.

### Compiling from source

Download the Boinc source from the Berkeley git repository:

    git clone git://boinc.berkeley.edu/boinc-v2.git boinc

In theory, you should just be able to do the following:

    cd boinc
    ./_autosetup
    ./configure --disable-client --disable-manager
    make

However, you may find you are missing packages during `_autosetup` and `configure`. The packages that have given us trouble are `openssl`, `mysql`, and `GLU*`. To assuage the configuration script, make sure you have the following:

    openssl libssl-dev libcurl4-openssl-dev
    mysql-server libmysql++-dev libmysqld-dev php5-mysql python-mysqldb
    freeglut3-dev (although we didn’t need graphics, so this could be
incomplete)

Once you get through `_autosetup` and `configure –disable-client –disable-manager`, don’t forget to `make`.

## openSUSE
### Server Installation

First, download the source code via `git`, which we placed in `/usr/local/src/`:

    cd /usr/local/src/boinc
    mkdir boinc
    git clone git://boinc.berkeley.edu/boinc-v2.git boinc

One can get the latest source code by running `git pull` in the `/usr/local/src/boinc` directory.

To begin the server installation,

    cd boinc
    ./_autosetup

If this complains, you’re missing something fundamental, like a compiler. The software prerequisites are listed for [Server and Graphic apps](http://boinc.berkeley.edu/trac/wiki/SoftwarePrereqsUnix).

Only the packages required for the server and graphical applications are needed (those for the client and manager are not). Everything required is available in `yast`, after translating package names and finding the right packages containing the missing libraries. The list of packages we had to install or verify were installed are:

    git make m4 libtool autoconf automake gcc gcc-c++
    pkg-config python(2.x) python-devel* python-mysql
    mysql sqlite3 sqlite3-devel apache2 apache2-mod_php5
    php5 php5-gd php5-fastcgi* libcurl-devel freeglut-devel
    libXmu-devel libXi-devel libjpeg8-devel FastCGI-devel

`*` may not be needed.

For `_autosetup` to work, make sure you have installed the needed compilers, like `gcc`. Next, we run the configure script to get it ready for installation. This checks compiler flags, libraries, etc. We want to
do it for the server only, so run

    ./configure --disable-client --disable-manager

This will most likely complain about missing libraries or headers. Although most packages appear as stated on the Boinc website, some packages do not provide all of the necessary libraries. To find what was missing, we ran the above `configure` command and looked for errors in the log which mentioned what library or header file was missing. We then searched `yast` for the file name (without extension), and made sure that the scope of the search included the “Provides” list. This almost always resulted in a match with some `*-devel` package which would satisfy `configure` after installation.

Below is a list of notable libraries that were not easily installed:

-   `X11` - The libraries weren't in a package together.
-   `libXmu-devel, libXi-devel` - These were needed to make the appropriate headers existed for the `configure` script to ensure that `GLUT` was installed.
-    `php5-cli` - This is in the `php5` module.
-    `mod_ssl` - This package is currently part of the standard `apache` package.

Lastly, we found that `configure` gave one warning concerning `fastcgi`:

    checking if CFLAG '-include fcgi_stdio.h' works... no
    configure: WARNING:  fcgi-stdio.h not found.
    ------------------------------------------------------------
    Disabling FCGI.  Will not build components that require FCGI
    ------------------------------------------------------------

You can look for where your `fastcgi` installation is by doing

  find / -name fcgi_stdio.h -print

The solution to this error is to symlink the `fcgi_.h` headers (for us, located in `/usr/include/fastcgi/`) to `/usr/include/` where `configure` is looking for them. This can be done with the one-liner:

    pushd /usr/include && for H in `ls -1 fastcgi/*.h`;\
        do HFILE=`basename $H`; ln -s $H $HFILE; done && popd

To ensure the configuration is properly set up, run the two commands again

  ./_autosetup
  ./configure --disable-client --disable-manager

If there are no warnings or errors, you can move onto `make`. To ensure that the distribution has been properly purged of previous `make`-related files, first run

    make distclean

This is especially important if you have `git pull`ed after having run `make` previously. Now you can run

    make

This should hopefully compile successfully and concludes the setup of the source code.

# Basic Project Initialization