Seastar comes with a few sample applications:

  * [httpd](https://github.com/cloudius-systems/seastar/tree/master/apps/httpd): a simple HTTP 1.1
    server capable of 7 serving million requests per second on a two-socket Xeon server
  * [seawreck](https://github.com/cloudius-systems/seastar/tree/master/apps/seawreck): an HTTP
    loader application, similar to [wrk](https://github.com/wg/wrk); useful for loading ```httpd```
    since ```wrk``` is limited by the host networking stack
  * [memcached](https://github.com/cloudius-systems/seastar/tree/master/apps/memcached): a
    [memcached](http://memcached.org/) compatible server that
    demonstrates sharding and inter-core communications in seastar.