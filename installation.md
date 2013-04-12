Seriesly has two main depedencies, [go][golang] and Couchstore.

## go

Seriesly is developed against go tip, but if it doesn't work on an
older version, please file a bug.

If you use homebrew or similar:

    brew install go

Otherwise, you can build from tip:

```bash
$ hg clone -u release https://code.google.com/p/go
$ hg checkout tip
$ cd src
$ ./all.bash
```

Make sure to add the bin folder under go checkout to the PATH.

## Couchstore

The following is how to install Couchstore on Ubuntu/Debian based systems:

```bash
$ git clone git://github.com/couchbase/couchstore.git
# Ubuntu/Debian
$ sudo aptitude install libsnappy g++ libtool automake liblua5.1-0
# Fedora/RHEL/CentOS
$ sudo yum install snappy-devel gcc-c++ libtool automake lua-devel libicu-devel v8-devel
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

    $ go get github.com/dustin/seriesly

This should place a `seriesly` binary in your path (wherever `$GOPATH`
points, or in go's bin directory).

[golang]: http://golang.org/