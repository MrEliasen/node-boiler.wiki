The cache components allows you to easily cache information using redis.

The following methods are available on the cache component:

| Method | Parameters | Output |
| --- | --- | --- |
| `.set(..)` | \<string\> key, \<string\> value, \<number\> ttl = 300 | Cache the `value`, under the `key` for `ttl` seconds.  |
| `.get(..)` | \<string\> key | Get cached information from `key`, returns null if expired/empty. |
| `.delete(..)` | \<string\> key | Deletes cached item from `key` |