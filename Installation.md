## Using Bioconda

SINA is available as a [Conda](https://conda.io/docs/index.html) package in the [Bioconda](https://bioconda.github.io) channel. To install, follow these steps:

1. Install [Miniconda](https://conda.io/miniconda.html) (skip if you've got conda already)

   Download the [MacOSX](https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh) or [Linux](https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh) Miniconda installer, execute it and follow the instructions it shows in the shell.

   ```bash
   if $(uname) == Linux; then
     wget https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
   else
     wget https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
   fi
   sh Miniconda3-lastest-*-x86_64.sh
   ```
2. Add the [conda-forge](https://conda-forge.org) and [Bioconda](https://bioconda.github.io) channels
   
   ```
   conda config --add channels conda-forge
   conda config --add channels bioconda
   ```    
3. Install SINA into a conda environment
   ```
   conda create -n sina sina
   ```

4. Activate and use environment
   ```
   source activate sina
   sina --help
   ```

   If you don't want to use environments, you need to set your `ARBHOME` environment variable to 
   point to the location of ARB (`<miniconda>/lib/arb`).

# From Source

### Prerequisites
To build SINA from source, you will need the following prerequisites (in addition to the usual build dependencies):
 - [ARB](http://www.arb-home.de) >= 6.0.0 (see [here](http://bugs.arb-home.de/wiki/building-arb-from-svn) for instructions to build from SVN).
 
   You will need the header files which aren't included in the tar balls offered at [arb-silva.de](ftp://ftp.arb-silva.de/ARB/builds/) or [arb-home.de](http://download.arb-home.de/release/latest/). The `libarb-dev` Debian package or the `arb-bio` Bioconda package include all necessary files.
 - [BOOST](http://www.boost.org/) >= 1.41

   You will need these libraries:
    - Program Options
    - Threads
    - Serialization
    - System
    - Unit Test Framework

### Building

SINA is built with `autotools`, so the usual `configure && make && make install` approach will work. 

If you cloned the source from github, generate the `configure` script first:
```
sh autogen.sh
```

Then run configure:
```
./configure --with-arbhome=path/to/arb/home \
            --with-boost=path/to/boost \
            --with-boost-libdir=path/to/boost/lib \
            --disable-docs
```

You can skip
 - `--with-arbhome` if your `$ARBHOME` points to your ARB installation. 
 - `--with-boost` and `--with-boost-libdir` if you have boost installed in a standard system location.
 - `--disable-docs` if you have LaTeX installed and would like to build the `man` file and the PDF.

Additional `configure` options:
 - `--enable-fat-tar`
   
    Changes install locations so that `make bindist-gzip` creates a tar ball containing all necessary libraries and a `sina` wrapper that allows moving the directory around.
 - `--enable-debug`

   Changes compile time options to build binaries suitable for debugging.

 - `--enable-profiling`

   Add profiling compile time options.
 - `--with-buildinfo=TEXT`

   Adds TEXT to SINA version information

Proceed with
```
make
make check
make install
```

If something goes wrong, add `V=1` to the `make` command line to see the full compiler directives. 

