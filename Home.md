# Related Documentation

* [Vercel Platform Docs](http://vercel.com/docs)
* [Vercel CLI Docs](http://vercel.com/docs/cli)

# Conventions

## Vercel CLI Exit Codes

When Vercel CLI exits, the exit code generally has a meaning. This may not always be true, but the intent is to have exit codes match this meaning.

* `0`: success (matching general unix convention)
* `1`: internal error
* `2`: help output (matching general unix convention)
* `3`: (reserved)
* `4`: user error
* `5`: external error (ex: API Error)
* `6-9`: (reserved)
* `10+`: (future exception-specific error codes)

