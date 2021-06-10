## Overview
This project sticks to high test coverage. Almost every line of code is covered with a test.
To ensure end to end correctness of functionality scany runs all tests on a real database for both
libraries `database/sql` and [`pgx`](https://github.com/jackc/pgx). Tests are fast, parallel and deterministic.

## Running tests
To run the tests, in the scany project root, type:

```
go test -v -race ./...
``` 

scany uses [CockroachDB](https://www.cockroachlabs.com/product/) to execute its tests. It will download, cache, and run the CockroachDB binary for you. It will
also clean up all data and resources after running the tests. It's very convenient since the only thing you need to run
the tests is an internet connection.

Alternatively, you can [download](https://www.cockroachlabs.com/docs/stable/install-cockroachdb-linux) the CockroachDB
binary yourself and pass the path to the binary into tests:

```
go test -v -race ./... -cockroach-binary cockroach
```
