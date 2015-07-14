Spinach is a scalable thread-safe Disque client providing [synchronous](Basic-usage),
[asynchronous](Asynchronous-API) and [reactive](Reactive-API) APIs. Multiple threads may share one connection if they avoid blocking operations such as `GETJOB`.
Multiple connections are efficiently managed by the excellent [netty](https://github.com/netty/netty) NIO
framework.

It is the first client based on [lettuce](https://github.com/mp911de/lettuce/wiki/About-lettuce) that provides an excellent foundation to build clients using the Redis protocol semantics.