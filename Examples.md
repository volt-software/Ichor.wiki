Cppelix has [examples](https://github.com/volt-software/cppelix/tree/master/examples) in the source code, but when it comes to showing the power of the design decisions, the following are especially interesting:

### [Multithreaded example](https://github.com/volt-software/cppelix/tree/master/examples/multithreaded_example)

The multithreaded example shows that an application can be made with N threads and communicate over different threads using the communication channel.

```c++
CommunicationChannel channel{};

std::thread t1([&channel](){ // (1)
    DependencyManager dm{};
    channel.addManager(&dm); // (2)
    /* ... other registrations ... */
    auto oneService = dm.createService<IOneService, OneService>(RequiredList<ILogger>, OptionalList<>); // (3)
    dm.start(); // consume thread
});
```

Breaking it down, in (1), we create a thread and we pass a reference to the created channel. In (2) we tell the channel to register a new dependency manager, allowing the channel to know where to send messages. (3) is where a service is created which contains the following code:

```c++
getManager()->getCommunicationChannel()->broadcastEvent<CustomEvent>(getManager(), getServiceId());
```

`getManager()` is a function all services have, it allows one to access the DependencyManager the service instance is registered to. Each DependencyManager has a communication channel, which can be used to broadcast events to all other managers registered to the same channel. In this case, an event of type CustomEvent is created, only needs the service id to be created. That means that the manager arguments given to the function is for the channel, allowing it to skip pushing the event to that particular manager.

In `OtherService.h`, registered to the second manager, the following handler is registered:
```c++
Generator<bool> handleEvent(CustomEvent const * const evt) {
    getManager()->pushEvent<QuitEvent>(getServiceId(), this);
    getManager()->getCommunicationChannel()->broadcastEvent<QuitEvent>(getManager(), getServiceId());

    // we dealt with it, false means don't let other services handle this event
    co_return false;
}
```

This event handler pushes a quit event on its own DependencyManager and broadcasts the same event type to the first DependencyManager, causing both threads to eventually exit and quitting the program.

Let's look at the generator/co_yield/co_return syntax in more depth:

### [Yielding Timer Example](https://github.com/volt-software/cppelix/tree/master/examples/yielding_timer_example)

The yielding timer shows how long-running tasks can be prevented from locking up the event loop for too long. Let's look at the `handleEvent()` function in `UsingTimerService.h`:

```c++
Generator<bool> handleEvent(TimerEvent const * const evt) { // (1)
    for(uint32_t i = 0; i < 5; i++) {
        //simulate long task
        std::this_thread::sleep_for(std::chrono::milliseconds(40));
        LOG_INFO(_logger, "Timer {} completed 'long' task {} times", getServiceId(), i);
        // schedule us again later in the event loop for the next iteration, don't let other handlers handle this event.
        co_yield false; // (2)
    }

    /* ... skipped for brevity ... */

    co_return false; // (3)
}
```

[Coroutines](https://en.cppreference.com/w/cpp/language/coroutines) in C++20 have the following syntax: `co_await` operator for blocking/sleeping the current thread, until woken up by the task being waited on. `co_yield` operator for suspending execution (and returning execution to caller) with a specific value. `co_return` operator to complete execution with a specific value.

Cppelix uses [cppcoro](https://github.com/lewissbaker/cppcoro) under the hood to implement its own Generator type. Generators essentially allow things like infinite data structures with lazy evaluation. This attribute is used by Cppelix to re-schedule the function later in the event loop.

The event handlers in Cppelix return generators with a return type `bool` (see (1)). The value returned determines if other handlers listening to the same event type (TimerEvent in this case) should also handle this specific event.

(2) shows the syntax on how to suspend execution of the handler and request a re-scheduling later in the loop, whereas (3) shows how to finish execution. Every time (2) is called and Cppelix comes back around to continue executing the handler, execution resumes as if the `co_yield` was a function that just returned a result (which is always void). This allows for easy pausing by the programmer.