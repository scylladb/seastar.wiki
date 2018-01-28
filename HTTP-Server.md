# Introduction
Seastar comes with a basic HTTP server library, that supports basic HTTP operations.

Like all other components in seastar, the http is based on futures and when implementing a handler you should make sure not to block the shard you are using for a long time.

## Building blocks

### http server and controller
Both found in `http/httpd.hh`.

The `httpd::http_server` is seastar http server implementation. To work properly it should be distributed (i.e have an instance on each of the shards), to simplify using the http_server, use the `http_server_control`.

The `httpd::http_server_control` is a wrapper of the http server that makes it easier to create and control an http server and is used to start and stop a server.

### routes
Each `http_server` has a `routes` object that is used to assign handlers to paths.

You add routes to the routes object using either `put` or `add`.
#### routes put


To start an http server, define an `httpd::http_server_control` and call its `start` method with a name and then listen.

The name you are using will be used by the metric layer when reporting your server metrics.

Note that `start` returns a future.

```
httpd::http_server_control my_server;
my_server.start("my-http-server").then([&my_server] {
    return my_server.listen(ipv4_addr{addess, port}).then([] {

    });
});

```



