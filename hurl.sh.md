## What is `hurl`?
[hurl](https://hurl.dev) is a command line tool to make HTTP requests. It can be used as an alternative to Postman. I've created a [custom shell script](https://github.com/Philosocode/okane/blob/main/hurl.sh) to make it easier to use `hurl` to query the Okane API. It assumes the API is accessible at `http://localhost:5000/api`.


## Setup
- install `hurl`: https://hurl.dev/docs/installation.html
- set the following environment variables: `OKANE_USER_EMAIL`, `OKANE_USER_PASSWORD`. These credentials will be used for authenticated requests (e.g. by updating `mise.local.toml).


## Usage
```sh
# ./hurl.sh <Requests/path/to/request/file> [hurl command line options. See https://hurl.dev/docs/manual.html#options]
./hurl.sh Requests/finance-records/getPaginatedFinanceRecords --verbose
```