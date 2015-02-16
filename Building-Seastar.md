# Building seastar on Fedora 20

Installing GCC 4.9 for gnu++1y:
* Beware that this installation will replace your current GCC version.
```
yum install fedora-release-rawhide
yum --enablerepo rawhide update gcc-c++
yum --enablerepo rawhide install libubsan libasan
```

Installing required packages:
```
yum install libaio-devel ninja-build ragel hwloc-devel numactl-devel
```

You then need to run the following to create the "build.ninja" file:
```
./configure.py
```
Note it is enough to run this once, and you don't need to repeat it before
every build. build.ninja includes a rule which will automatically re-run
./configure.py if it changes.

Then finally:
```
ninja-build
```

# Building seastar in Docker container

To build a Docker image:

```
docker build -t seastar-dev .
```

To launch a container:

```    
$ docker run -v $HOME/seastar/:/seastar -i -t seastar-dev /bin/bash
```

Finally, to build seastar inside the container:

```    
cd /seastar
ninja-build
```
