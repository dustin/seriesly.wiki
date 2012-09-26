Seriesly has to main depedencies, golang tip and Couchstore.

## golang 

Seriesly is developed against golang tip branch, in order to build:

```bash
$ hg clone -u release https://code.google.com/p/go
$ hg checkout tip
$ cd src
$ ./all.bash
```

Make sure to add the bin folder under golang checkout to the PATH.

## Couchstore

The following is how to install Couchstore on Ubuntu/Debian based systems:

```bash
$ git clone git://github.com/couchbase/couchstore.git
$ sudo aptitude install libsnappy g++ libtool automake liblua5.1-0
$ cd couchbase
$ ./config/autorun.sh
$ ./configure
$ make
$ sudo make install 
# Add this to your bash.rc or zsh.rc
$ export LD_LIBRARY_PATH=/usr/local/lib/
```

## Seriesly

Building Seriesly from source is easy:

```bash
$ git://github.com/dustin/seriesly.git
$ go get
$ go build
```
