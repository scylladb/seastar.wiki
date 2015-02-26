* Build Seastar [Building Seastar](https://github.com/cloudius-systems/seastar/wiki/Building-Seastar).

* Seastar Memcached will be avialable at _**/PATH/TO/SEASTAR/build/release/apps/memcached/**_. 

* For seeing all the available options to run Seastar Memcached, use the following command:
```
/PATH/TO/SEASTAR/build/release/apps/memcached/memcached -h
```

* Sample Seastar Memcached execution:

  - For running Seastar Memcached with posix network stack, 4 cpus  and the server listening on the port 11212, use the following command: 
```
/PATH/TO/SEASTAR/build/release/apps/memcached/memcached --network-stack posix --smp 4 --port 11212
```
  - For running Seastar Memcached with DPDK backend, setting ip 192.168.10.1, netmask 255.255.255.0, 4 cpus  and the server listening on the port 11212, use the following command: 
```
sudo /PATH/TO/SEASTAR/build/release/apps/memcached/memcached --network-stack native --dpdk_pmd --dhcp 0 --host-ipv4-addr 192.168.0.1 --netmask-ipv4-addr 255.255.255.0 --smp 4 --port 11212
```
