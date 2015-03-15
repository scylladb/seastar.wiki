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

# User-defined command-line options
# Debugging a Seastar program
handle SIGUSR1 pass noprint
handle SIGALRM pass noprint
