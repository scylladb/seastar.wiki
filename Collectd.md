# Info
[Collectd](http://collectd.org/) is a deamon / set of plug-ins to collect and aggregate counter metrics from various sources for either (semi-)realtime or later viewing and analysis. 

## Installing
On fedora (and probably other redhat derivatives):
`sudo yum install collectd`

## Config
Vanilla installation will neither listen nor record any data. Again, on fedora-ish installs, edit a file
`/etc/collectd.d/<myconfig>.conf`. A minimal setup (according to manual) to get data collected and stored would be:

    LoadPlugin network
    LoadPlugin logfile
    LoadPlugin rrdtool
    
    <Plugin "network">
        Listen "<ip-address>" "<port>"
    </Plugin>
    <Plugin "rrdtool">
        DataDir "/var/lib/collectd/rrd"
        CacheFlush 120
        WritesPerSecond 50
    </Plugin>

The network plugin section tells the daemon to listen for data packets on `<ip-address>:<port>`, which can be either a uni- or multicast address. Note that multiple "Listen" entries can be added to gather data from more than one ip/interface. 

The RRD tool section will enable data being written in this format, organized by host, plugin, plugin-instance, type and type-instance. From this it can be later plotted and analyzed. 

_(Note: the rrd files will be incrementally written to, using caching, flushing and whatnot, thus "realtime" graphing via this will have quite some delay, which can (probably) be tuned by the abobe cache and writing parameters. At the price of performance (?))_

Taken from [Collectd networking](https://collectd.org/wiki/index.php/Networking_introduction) and [Collectd rrd plugin](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_rrdtool)
