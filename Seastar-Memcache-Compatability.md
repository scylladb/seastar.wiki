Seastar memcache is a compatible with stock memcache.
The following operations are supported:
- set
- cas
- add
- replace
- get
- gets
- delete
- flush_all
- version
- stats (partial)
- incr
- decr

The following operations are note yet supported:
- append
- prepend
- stats (partial)
- touch
- slabs
- lru_crawler
- verbosity
- quit
- shutdown

Protocols:
* Text - supported
* Binary - Not supported

Transport:
* TCP - supported
* UDP - supported

Found a feature you need in the the unsupported list?
Let us know, or send a patch!


