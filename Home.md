# Related Documentation

* [Vercel Platform Docs](http://vercel.com/docs)
* [Vercel CLI Docs](http://vercel.com/docs/cli)

# Conventions

## Vercel CLI Exit Codes

When Vercel CLI exits, the exit code generally has a meaning. This may not always be true, but the intent is to have exit codes match this meaning.

* `0`: success
* `1`: internal CLI error
* `2`: help output 
* `3`: command deprecated
* `4`: user error
* `5`: CLI dependency error
* `6-9`: (reserved)
* `10+`: (future exception-specific error codes)

These codes follow unix conventions:

* `0` is success
* non-`0` is failure
* `1` is a generic error
* `2` is help output

They are also inspired by HTTP status code conventions:

* `3` is similar to 300-level redirects
* `4` is similar to 400-level user errors
* `5` is similar to 500-level system errors



