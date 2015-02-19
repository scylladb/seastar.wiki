The following describe the details of the Memcached benchmark making it reproducible. Let us know if you find anything is missing.

### Latest Results (Feb 19)

CPU	| Seastar Memcached with DPDK | Stock Memcached  (multi process)
--------|-----------------------------|---------------------
2      | 553175.5 |	350844
4      | 1021918  |	615270
6      | 1703790  |	857428
8      | 2149162  |	1102417
10     | 2629885  |	1335069
12     | 2870919  |	1528598
14     | 3217044  |	1726642
16     | 3460167  |	1887060
18     | 4049397  |	2167573
20     | 4426457  |	2281064
### Test bed:
* **Server 1**: Memcache server
* **Server 2**: Memcache Client - [memaslap](http://docs.libmemcached.org/bin/memaslap.html)

### Software

#### Server 1 (Stock Memcached) Setup:
* Memcached version 1.4.17
* One, single threaded, Memcached process per CPU

#### Server 1 (Seastar Memcached with DPDK) Setup:
1. Fetch dpdk from upstream (support for i40e is not sufficient in 1.8.0)
2. update config/common_linuxapp
3. update CONFIG_RTE_MBUF_REFCNT to 'n'
4. update CONFIG_RTE_MAX_MEMSEG=4096
5. follow instructions from Seastar readme on [DPDK installation for 1.8.0](https://github.com/cloudius-systems/seastar#building-with-a-dpdk-network-backend)
  * hugepages define 2048,2048 pages
  * compile seastar

6. sudo build/release/apps/memcached/memcached --network-stack native --dpdk-pmd --dhcp 0 --host-ipv4-addr $seastar_ip --netmask-ipv4-addr 255.255.255.0 --collectd 0 --smp $cpu

#### Server 2 (memaslap) Setup

* memaslap from libmemcached-1.0.18
* Disable irqbalance
* Fix the irq smp_affinity of the 40Gb card to invoke each interrupt on a single cpu
```
for $cpu < 6 
for ((i = 0; i < 12; ++i)); do taskset -c $i memaslap -s $seastar_ip:11211 -t 60s -T 1 -c 60 -X 64 & done

for $cpu >= 6 
for ((i = 0; i < 52; ++i)); do taskset -c $i memaslap -s $seastar_ip:11211 -t 60s -T 1 -c 60 -X 64 & done
```

* verify there are no misses in each test - restart memcached for each test

### Hardware
Same as [HTTPD Test](https://github.com/cloudius-systems/seastar/wiki/HTTPD-benchmark#hardware)
