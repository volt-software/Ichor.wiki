Cppelix is a re-imagining of [Celix](https://github.com/apache/celix)/[OSGi](https://www.osgi.org/developer/specifications/), with a focus on usage in real-time/embedded systems.

# Target audience

While Cppelix focuses on real-time/embedded systems, there is a particular subset that is targeted. Using OSGi means that a system is big enough to have very dynamic, and often distributed, software system. Implicitly, this means that it is overkill to use on a single microcontroller. Rather, Cppelix is intended to be used on multi-core systems running a (real-time) OS, or within a (docker) container.

# Important design decisions

The [readme](https://github.com/volt-software/cppelix/blob/master/README.md) already lists a couple of reasons Cppelix was created, but there are reasons behind those.

### Reduce prevalence of multi-threading bugs

The biggest issue in Celix right now is getting its programs stable and bug-free. [Especially](https://github.com/apache/celix/issues/268) [data](https://github.com/apache/celix/issues/205) [races](https://github.com/apache/celix/issues/188) [and](https://github.com/apache/celix/issues/129) [potential](https://github.com/apache/celix/issues/103) [deadlocks](https://github.com/apache/celix/issues/101) [occur](https://github.com/apache/celix/issues/222) [often](https://github.com/apache/celix/issues/221).

There are multiple reasons why multi-threading is desired:
* Performance for scalable applications
* Reduce impact of real-time tasks on other real-time tasks on same system / schedulability

Celix has a model where the any thread is allowed to read and modify framework resources as well as having registered services execute tasks on any thread. This requires complicated locking schemes to ensure correctness. 

As far as scheduling goes, some usages of Celix rely on execution on separate threads. An example being handling a message in a pubsub setting: a high priority message arrives for a specific scope/topic combination and you've configured your software to only have one subscriber and thus assume you decrease interferences on your message handling. However, not only does the pubsub implementation require a mutex before it can execute the user task, if you do any sending of messages, there are a slew of mutexes to go through as well. This complicates ensuring your code runs within a specified timeframe.

Cppelix mitigates this complexity with the following solutions:

#### Event loop
Cppelix forces users to allocate threads up-front and purposely decide which components execute on these threads. On top of that, Cppelix introduces an event loop which consumes the entire thread. Any function to be executed has to request to be run on this event loop, forcing the insertion and extraction of these requests be thread-safe, but nothing else. This removes the need for locking on big parts of the software and makes reasoning over code much more intuitive and thus, easier.

#### Event Priorities & Preemption AKA Schedulability (partially implemented!)
By allowing events pushed onto the loop to have a priority, high priority tasks can be forced to run before other tasks, even if inserted at a later moment. 

Further increasing the ability to control the execution of event loops, all user events, but not the dependency manager events, are implemented with C++20's coroutines. This allows the user control to "interrupt" execution of an event handler in a controlled manner. Every time the event handler yields, the event loop will schedule the continuation of the event handler at the end of the event loop.


### Code as configuration

Configuring [celix bundles, celix containers](https://github.com/apache/celix/blob/master/documents/getting_started/creating_a_simple_bundle.md), [service dependencies](https://github.com/apache/celix/blob/master/documents/getting_started/using_services_with_cxx.md) is a lot of work in Celix. Moreover, adding dependencies or trackers can be done at run-time as well. It is easy, and already done in several locations such as  to introduce multiple places where 

