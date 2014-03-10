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

Couchstore is no longer a dependency.

## Seriesly

Building Seriesly from source is easy:

    $ go get github.com/dustin/seriesly

This should place a `seriesly` binary in your path (wherever `$GOPATH`
points, or in go's bin directory).

[golang]: http://golang.org/