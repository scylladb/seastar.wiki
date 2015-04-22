This is a list of future topics for upcoming chapters of the [[Seastar Tutorial|Seastar-Tutorial]].

# More about chaining continuations
We already saw chaining example in slow() in the first part of the tutorial. talk about the return from then, and returning a future and chaning more thens.

# Handling exceptions

An exception thrown in a continuation, if implicitly captured by the system and stored in the future.
A future that stores such an exception is similar to a ready future in that it can cause its continuation
to be launched, but it does not contain a value -- only the exception.

Calling ```.then()``` on such a future skips over the continuation, and transfers the exception for the input future (the object on which ```.then()``` is called) to the output future (````.then()```'s return value).

This default handling parallels normal exception behavior -- if an exception is thrown in straight-line
code, all following lines are skipped:

```c++
    line1();
    line2(); // throws!
    line3(); // skipped
```

is similar to

```c++
    return line1().then([] {
        return line2(); // throws!
    }).then([] {
        return line3(); // skipped
    });
```

Usually, aborting the current chain of operations and returning an exception is what's needed, but sometimes
more fine-grained control is required.  There are several primitives for handling exceptions:

 1. ```.then_wrapped()```: instead of passing the values carried by the future into the continuation, 
    ```.then_wrapped()``` passes the input future to the continuation.  The future is guaranteed to be in
    ready state, so the continuation can examine whether it contains a value or an exception, and take
    appropriate action.
 2. ```.finally()```: similar to a Java ```finally``` block, a ```.finally()``` continuation is executed
    whether or not its input future carries an exception or not.  The result of the finally continuation
    is its input future, so ```.finally()``` can be used to insert code in a flow that is executed
    unconditionally, but otherwise does not alter the flow.

# More about Seastar's event loop
Mention the event loop (scheduler). remind that continuations on the same thread do not run in parallel, so do not need locks, atomic variables, etc (different threads shouldn't access the same data - more on that below). continuations obviously must not use blocking operations, or they block the whole thread.

Talk about polling that we currently do, and how today even sleep() or waiting for incoming connections or whatever, takes 100% of all CPUs.

# More about sharding

# Introducing Seastar's network stack

Mention that our main mode of operation is to take a L2 (Ethernet) interface (vhost or dpdk) and on top of it we built (in Seastar itself) an L3 interface (TCP/IP). Start to give examples of connect, read, write, temporary-buffer, etc.

# Distributed

# Shared-ptr

About how useful lw_shared_ptr is for capture.

# User-defined command-line options
# Debugging a Seastar program
handle SIGUSR1 pass noprint
handle SIGALRM pass noprint

# Promise objects

As we already defined above, An **asynchronous function**, also called a **promise**, is a function or object which returns a future and arranges for this future to be eventually resolved. As we already saw, an asynchronous function is usually written in terms of other asynchronous functions, for example we saw the function `slow()` which waits for the existing asynchronous function `sleep()` to complete, and then returns 3:

```c++
future<int> slow() {
    using namespace std::chrono_literals;
    return sleep(100ms).then([] { return 3; });
}
```

The most basic building block for writing promises is the **promise object**, an object of type `promise<T>`. A `promise<T>` has a method `future<T> get_future()` to returns a future, and a method `set_value(T)`, so resolve this future. An asynchronous function can create a promise object, return its future, and the `set_value` method to be eventually called - which will finally resolve the future it returned.

CONTINUE HERE. write an example, e.g., something which writes a message every second, and after 10 messages, completes the future.

