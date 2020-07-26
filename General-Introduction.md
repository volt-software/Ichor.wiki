Cppelix is a re-imagining of [Celix](https://github.com/apache/celix)/[OSGi](https://www.osgi.org/developer/specifications/), with a focus on usage in real-time/embedded systems. 

# History

Celix's first commit is:
```
commit 8a8388721ad35764e128bb6dd106f8d2c1ba9ca9
Author: Alexander Broekhuis <abroekhuis@apache.org>
Date:   Thu Dec 9 09:16:56 2010 +0000
```

But Celix is an implementation of OSGi, which had its first release back in May 2000. OSGi originally intended to bring Java into embedded systems by improving upon Java's modularity system so that applications can add and remove functionality at run-time, without having to stop applications. Embedded systems generally have to last multiple years, if not decades. OSGi's modular setup provides a great opportunity to decouple business logic from unlderying technologies, a great boon in keeping a system up to date for such long periods of time. However, Java still faces some issues in the real-time field. Quoted from an article on [embedded.com](https://www.embedded.com/enhancing-osgi-with-real-time-java-support/):

> Unfortunately, OSGi is not particularly well-equipped for real-time because the platform itself and many of its bundles are Java programs and inherit Java’s issues with real-time. These issues include: a fuzzy priority scheduling; the garbage collectors, which introduce high latency and overhead; and the byte- code execution model which is slow when compared against C/C++ native applications.

The same article notes that communities are working to resolve these issues in the real-time specification for Java.

The creation of Celix then was to fill in the gap at Thales for usage in their hard real-time systems but also have interoperability with their existing Java codebase. Over the years then, Celix continued to adhere to the OSGi specification as well as possible and implemented a significant part of the OSGi compendium. An examples of this is the amdatu-compatible [Remote Services](https://github.com/apache/celix/tree/master/bundles/remote_services) in Celix. But functionality outside of OSGi is provided as well, such as the [stateless pubsub](https://github.com/apache/celix/tree/master/bundles/pubsub) bundle.

Over the years, even research projects have added important functionality on top of OSGi software systems. [INAETICS](https://www.inaetics.org/), for example, has introduced [self-healing](https://www.inaetics.org/wp-content/uploads/2015/12/ApacheCon_2015_Self_Healing_Systems_using_Distributed_OSGi_incSymbols.pdf) and [high-availability](https://www.inaetics.org/wp-content/uploads/2013/11/SmartSystemsArchitecture.pdf) real-time systems using Celix.

Because the start of OSGi and Celix lay before the introduction of modern C++, as well as the negative sentiment towards C++ in the industry back then, the language of choice for Celix was C. But in 2020, we have a lot more options. Modern C++ has introduced a lot of major and minor improvements over the language, compilers have gotten a lot better and sentiment against C++ is changing. Moreover, other systems-level languages such as Rust and Swift have been introduced as well. Features such as coroutines, lambdas, better (and sometimes completely statically checked) memory management and RAII have made modern languages much better equipped to deal with the ever-growing complexity in software systems.

And the pressure of ever-growing complexity can definitely be felt in Celix. Users of Celix have reported using tens to hundreds of concurrently active threads, reported data races and deadlocks. When new features, such as the iovec TCP admin implementation, are merged, difficult to debug bugs appear often. And therein lies the issue: because of the age of OSGi and Celix, neither have had to think much about highly-scalable systems. As of writing, the OSGi specification does have a compendium on Promises, but makes no real attempt at reducing the chance of introducing multithreading-related bugs into the software.

It is at this point that the idea of Cppelix was born: too many issues, a need for reducing code complexity while increasing functional complexity and a desire to use modern programming language concepts.

Further resources: [[1]](https://www.cs.colorado.edu/~kena/classes/5828/s12/presentation-materials/greenebrendan.pdf), [[2]](https://www.embedded.com/enhancing-osgi-with-real-time-java-support/), [[3]](https://archive.fosdem.org/2015/interviews/2015-pepijn-noltes/)

# Target audience

While Cppelix focuses on real-time/embedded systems, there is a particular subset that is targeted. Using OSGi means introducing complexity. This complexity is only worth it when building a system that is big enough to have a very dynamic, and often distributed, design. Implicitly, this means that it is overkill to use on a single microcontroller. Rather, Cppelix is intended to be used on multi-core systems running a (real-time) OS, or within a (docker) container.

# Achieving semi-real-time scheduling and reduce complexity

The biggest impact on Cppelix is that way that it forces users to think about threading up-front. By forcing usage of an event loop, handling events and tasks all become single-threaded. Therefore, entire classes of bugs within services completely disappear, unless the user uses threads inside the service.

Conceptually, every change in the system, be it starting/stopping a service, requesting dependencies, executing tasks, is an event on the event loop and handled in order. However, to ensure real-time scheduling, two major features are used: C++20 coroutines and priority-based event scheduling. These two combined ensure that fixed-priority voluntary pre-emptive scheduling is possible.

Although the target of Cppelix is running inside a container and thus cannot give any hard real-time promises, it is still valuable and possible to use [Liu&Layland's (1973) Least Upper Bound](https://dl.acm.org/doi/10.1145/321738.321743) or [Bini&Buttazzo&Buttazzo's (2003) Hyperbolic Bound](https://ieeexplore.ieee.org/document/1214341) methods to verify schedulability. 

By measuring the execution times of all events on a target system, it is possible to use these methods exactly because Cppelix flattens everything to a single thread.

But what if you really need multiple threads to achieve the desired performance targets?

Cppelix provides an abstraction to have two threads, each running their own instance of an event loop, communicate with each other in a thread-safe manner. However, while evaluating schedulability is possible on one thread, proving schedulability of multiple threads is a lot more difficult and Cppelix does not currently have any mechanisms to mitigate this.

Further reading: [[1]](https://www.geeksforgeeks.org/fixed-priority-pre-emptive-scheduling/), [[2]](http://ppedreiras.av.it.pt/resources/str1617/docs/STR-5.pdf)