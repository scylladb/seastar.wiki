NAT adapter is the feature to share one NIC between Linux network stack and SeaStar network stack with DPDK.
The adapter shares IP/MAC address with DPDK NIC device, passthrough packets to Linux network stack via TAP adapter.

### Prerequire
You need DPDK environments (DPDK supported NIC, hugetlbfs, uio driver...), and following kernel modules: tun, vhost_net

### Usage
We have scripts and configuration files to automatically configure NAT adapter, in scripts/.

There are three example config files, dpdk.config, nat.config, virtio.config.
To use NAT adapter, you need to change NIC name / NIC driver name on the config file.
```
cd scripts/
vi nat.config
```

To install NAT adapter, run install.sh:
```
sudo ./install.sh nat.config
```

To run SeaStar with NAT adapter, run run.sh:
```
sudo ./run.sh nat.config
```

After startup of SeaStar application, your Linux machine should able to connect Internet without any extra network configurations, and you should able to use same IP address.

