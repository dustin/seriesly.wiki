Seriesly is a time series database with a simple API.  This document
describes the current protocol.

# Managing Databases

## Creating a Database

`PUT /dbname` will create the `dbname` database.  Example using curl:

    curl -XPUT http://localhost:3133/dbname
