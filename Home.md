Seriesly is a time series database with a simple API.  This document
describes the current protocol.

# Managing Databases

## Creating a Database

`PUT /dbname` will create the `dbname` database.  Example using curl:

    curl -XPUT http://localhost:3133/dbname

## Listing Databases

`GET /_all_dbs` will list all known databases on the server.  Example:

    curl http://localhost:3133/_all_dbs

yields

    ["dbname"]


## Deleting a Database

`DELETE /dbname` will delete the `dbname` database.  Example using
curl:

    curl -XDELETE http://localhost:3133/dbname

# Storing Data

To store a JSON document with a system-generated timestamp, just
`POST` to `/dbname`.  Example:

    curl -XPOST -d @sample.json http://localhost:3133/testdb

(storing with user-generated timestamps is a TODO item)
