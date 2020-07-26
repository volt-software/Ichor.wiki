# Important design decisions

The [readme](https://github.com/volt-software/cppelix/blob/master/README.md) already lists a couple of reasons Cppelix was created, but there are motivations behind those.

## Reduce prevalence of multi-threading bugs

The biggest issue in Celix right now is getting its programs stable and bug-free. [Especially](https://github.com/apache/celix/issues/268) [data](https://github.com/apache/celix/issues/205) [races](https://github.com/apache/celix/issues/188) [and](https://github.com/apache/celix/issues/129) [potential](https://github.com/apache/celix/issues/103) [deadlocks](https://github.com/apache/celix/issues/101) [occur](https://github.com/apache/celix/issues/222) [often](https://github.com/apache/celix/issues/221).

There are multiple reasons why multi-threading is desired:
* Performance for scalable applications
* Reduce impact of real-time tasks on other real-time tasks on same system / schedulability

Celix has a model where the any thread is allowed to read and modify framework resources as well as having registered services execute tasks on any thread. This requires complicated locking schemes to ensure correctness. 

As far as scheduling goes, some usages of Celix rely on execution on separate threads. An example being handling a message in a pubsub setting: a high priority message arrives for a specific scope/topic combination and you've configured your software to only have one subscriber and thus assume you decrease interferences on your message handling. However, not only does the pubsub implementation require a mutex before it can execute the user task, if you do any sending of messages, there are a slew of mutexes to go through as well. This complicates ensuring your code runs within a specified timeframe.

Cppelix mitigates this complexity with the following solutions:

#### Event loop
Cppelix forces users to allocate threads up-front and purposely decide which components execute on these threads. On top of that, Cppelix introduces an event loop which consumes the entire thread. Any function to be executed has to request to be run on this event loop, forcing the insertion and extraction of these requests be thread-safe, but nothing else. This removes the need for locking on big parts of the software and makes reasoning over code much more intuitive and thus, easier.

#### Event Priorities & Preemption AKA Schedulability
By allowing events pushed onto the loop to have a priority, high priority tasks can be forced to run before other tasks, even if inserted at a later moment. 

Further increasing the ability to control the execution of event loops, all user events, but not the dependency manager events, are implemented with C++20's coroutines. This allows the user control to "interrupt" execution of an event handler in a controlled manner. Every time the event handler yields, the event loop will schedule the continuation of the event handler at the end of the event loop.


## Code as configuration

Configuring [celix bundles, celix containers](https://github.com/apache/celix/blob/master/documents/getting_started/creating_a_simple_bundle.md), [service dependencies](https://github.com/apache/celix/blob/master/documents/getting_started/using_services_with_cxx.md) is a lot of work in Celix. Moreover, adding dependencies or trackers are all done at run-time as well. Cppelix tries as much as possible to minimise the lines of code required to configure your software.

Registering a new service, with properties, is very concise:
```c++
dm.createService<Interface, Implementation>(RequiredList<ILogger, INetwork, IMore>, OptionalList<>, CppelixProperties{{"LogLevel", LogLevel::Trace}});
```

This is equivalent to the following Celix code:
```c++
    Properties props;
    props["LogLevel"] = "trace";

    auto &cmp = mng->createComponent<Implementation>()
        .addInterface<Interface>(INTERFACE_VERSION, props)
        .setCallbacks(nullptr, &Implementation::start, &Implementation::stop, nullptr);

    cmp.createServiceDependency<ILogger>()
            .setRequired(true)
            .setVersionRange(ILOGGER_RANGE)
            .setCallbacks(&Implementation::setLogger);

    cmp.createServiceDependency<INetwork>()
            .setRequired(true)
            .setVersionRange(INETWORK_RANGE)
            .setCallbacks(&Implementation::setNetwork);

    cmp.createServiceDependency<IMore>()
            .setRequired(true)
            .setVersionRange(IMORE_RANGE)
            .setCallbacks(&Implementation::setMore);
```

The benefit is two-fold: first, the templated configuration is type-safe and generate compile-time errors if missing properties/functions. Second, copy and paste errors are much less prevalent.

Furthermore, adding trackers is also very easy:
```c++
struct IRequestedInterface : virtual public IService {
    static constexpr InterfaceVersion version = InterfaceVersion{1, 0, 0};
};

struct ImplementationClass final : public IRequestedInterface, public Service {
    bool start() final { /* ... */ }
    bool stop() final { /* ... */ }
}

struct IExample : virtual public IService {
    static constexpr InterfaceVersion version = InterfaceVersion{1, 0, 0};
};

struct ExampleService final : public IExample, public Service {
    bool start() final {
        _trackerRegistration = getManager()->registerDependencyTracker<IRequestedInterface>(getServiceId(), this);
    }

    bool stop() final {
        _trackerRegistration.reset(nullptr);
    }

    void handleDependencyRequest(IRuntimeCreatedService*, DependencyRequestEvent const * const evt) {
        // a service got created with a dependency on IRequestedInterface, better make sure the dependency gets created
        _createdDependencies.emplace(evt->originatingService, getManager()->createServiceManager<IRequestedInterface, ImplementationClass>(CppelixProperties{{"Filter", Filter{ServiceIdFilterEntry{evt->originatingService}}}}));
    }

    void handleDependencyUndoRequest(IRuntimeCreatedService*, DependencyUndoRequestEvent const * const evt) {
        // a service got removed with a dependency on IRequestedInterface, remove stored reference
        _createdDependencies.erase(evt->originatingService);
    }
private:
    std::unique_ptr<DependencyTrackerRegistration> _trackerRegistration;
    std::unordered_map<uint64_t, IRequestedInterface*> _createdDependencies;
};
```

Whereas in the celix [c tracker example](https://github.com/apache/celix/blob/master/examples/celix-examples/track_tracker_example/src/activator.c) it is difficult to figure out the flow of the program. However, it has to be said that the [experimental c++ tracker example](https://github.com/pnoltes/celix/blob/feature/cxx/misc/experimental/cxx_framework/examples/Introduction/src/TrackExample.cc) improved on this a lot.