The next version, PhantomJS 2, is still in the development. It will be based on Qt 5.

As of May 2014 it is based on webkit 538.1 (7 months old).

## Source code

````
git clone git://github.com/ariya/phantomjs.git
cd phantomjs
````

## Building

**Warning**: Building PhantomJS 2 from source can take a very long time (~30 minutes with 4 parallel compile jobs).

### Linux

First, install the development packages of the following tools and libraries: GNU C++ compiler, bison, flex, gperf, Perl, Ruby, SQLite, FreeType, FontConfig, OpenSSL, and ICU. The actual package names may vary from one distribution to another.

On Debian-based distro (tested on Ubuntu 14.04), just run:

```bash
sudo apt-get install g++ flex bison gperf ruby perl \
  libsqlite3-dev libfontconfig1-dev libicu-dev libfreetype6 libssl-dev \
  libpng-dev libjpeg-dev
```
Note: It is recommend also to install `ttf-mscorefonts-installer` package.

On Fedora-based distro (tested on CentOS 6), just run:
```bash
sudo yum -y install gcc gcc-c++ make flex bison gperf ruby \
  openssl-devel freetype-devel fontconfig-devel libicu-devel sqlite-devel \
  libpng-devel libjpeg-devel
```

Then, launch the build:
```bash
./build.sh --confirm
```

**NOTE:** Using `sh`, instead of `bash` explicitly, has been reported to fail on some systems.

### Mac OS X
Launch the build:
```bash
./build.sh --confirm --qt-config "-I /usr/local/include/ -L /usr/local/lib/"
```

If build failed with the following message:
```
make[1]: *** No rule to make target `qt/mkspecs/macx-g++/qmake.conf', needed by `Makefile.phantomjs'.  Stop.
make: *** [sub-src-phantomjs-pro-make_first-ordered] Error 2
````
try this:
  * make sure you have no system-installed cmake and qmake as phantomjs uses its own (you may need to `brew unlink cmake` etc)
  * make sure you have no auto-generated Makefiles from previous builds (those failed ones) - like `src/Makefile.phantomjs`
  * run `make clean` in order to delete all previously generated files
  * run `./build.sh --confirm`

### FreeBSD

You will need to edit build.sh:

  * Add `OSTYPE=freebsd`
  * Change the two `make -j$COMPILE_JOBS` lines near the end to call `gmake` instead of `make`
  * Follow the Linux instructions above

### Windows

**NOTE:** ``MSVC2012`` is the toolchain currently supported.

After you get the source code, clone [this repository](https://github.com/Vitallium/phantomjs-3rdparty-win) to `src\qt\3rdparty`. This will download all 3rd party libraries, headers, which are needed to build PhantomJS 2 on Windows.

**NOTE:** Repository contains libraries for MSVC2012. If you need other versions, please let me know ([Vitallium](https://github.com/Vitallium)) by creating an issue in repository.

**NOTE:** You must have Perl, Python, and Ruby on PATH.

Use Visual Studio Command Prompt, go to `src\qt\qtbase`, and run `configure.bat`.  This might fail, but you should get `src\qt\qtbase\bin\qmake.exe`.

Now you are ready to build. Use Visual Studio Command Prompt and run

```
build.cmd
```

from top directory.  The results will go into `bin`.

## Further Development

We have two development repositories: [KDAB](https://github.com/KDAB/phantomjs) and [Vitallium's](https://github.com/Vitallium/phantomjs-qt5). We're in the process of merge these two repositories into one.

The main goal before we will create a branch for 2 version is make PhantomJS build on all supported platforms: Linux, OS X and Windows. Those repositories can be found at:

  * KDAB repository: https://github.com/KDAB/phantomjs
  * Vitallium's repository: https://github.com/Vitallium/phantomjs