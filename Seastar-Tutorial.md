This is a new experimental tutorial. Please refer to [the original tutorial](https://github.com/cloudius-systems/seastar/wiki/Tutorial) for a different one.

# Introduction
Talk about Seastar, event-driven programming, shared-nothing, and futures and promises
# Getting started

The simplest Seastar program is this:

```c++
#include "core/app-template.hh"
#include "core/reactor.hh"
#include <iostream>

int main(int argc, char** argv) {
    app_template app;
    app.run(argc, argv, [] {
            std::cout << "Hello world\n";
            engine_exit();
    });
}

```

As in this example, each Seastar program must define, and run, an `app_template` object. This object starts the main event loop on one or more CPUs, and then runs the given function (in this case an unnamed function, a *lambda*) once.

The `engine_exit()` call is necessary in this example. Otherwise, the the event loops continue indefinitely, and the program will hang after printing the "Hello world" message. In a more typical Seastar program, the application will indeed wish the event loop and, for example, process incoming packets, until explicitly exited.

To compile this program, use the command

```sh
c++ `pkg-config --cflags --libs build/release/seastar.pc` getting-started.cc
```

Linux's pkg-config tool is useful for easily determining the compilation and linking paramters needed for various libraries, including Seastar.

The program now runs as expected:
```
$ ./a.out
Hello world
$
```

# Seastar threads


# User-defined command-line options
# Debugging a Seastar program
handle SIGUSR1 pass noprint
handle SIGALRM pass noprint
