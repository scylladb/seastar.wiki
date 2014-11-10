This page documents Seastar's TCP/IP stack.

## Limitations

### ARP

* ARP cache validation (i.e. expiration of out-of-date entries) [RFC 1122](http://tools.ietf.org/html/rfc1122)
* IPv4 address conflict detection [RFC 5227](http://tools.ietf.org/html/rfc5227)

### TCP

* TCP retransmission timer (various limitations) [RFC 6298](http://tools.ietf.org/html/rfc6298)
* No congestion control [RFC 5681](http://tools.ietf.org/html/rfc5681)