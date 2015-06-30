Unix Domain Sockets
===================

spinach supports Unix Domain Sockets for connecting to Disque. 

**Connecting to Disque using DisqueURI**

```java
DisqueURI disqueUri = DisqueURI.Builder
                             .disqueSocket("/tmp/disque")
                             .withPassword("authentication")
                             .build();

DisqueClient client = new DisqueClient(disqueUri);
```

**Connecting to Disque using String DisqueURI**

```java
DisqueURI disqueUri = DisqueURI.create("disque-socket:///tmp/disque");
DisqueClient client = new DisqueClient(disqueUri);
```

Unix Domain Sockets are inter-process communication channels on POSIX compliant systems. They allow to exchange data between processes on the same host operating system. When using Disque, which is usually a network service, Unix Domain Sockets are usable only if connecting locally to a single instance. 

Unix Domain Socket connections are currently limited to Linux x86_64 systems with a minimum netty version of 4.0.26.Final. You can, however, port the native library to your system. The netty guys would appreciate. You can check [here](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22io.netty%22%20AND%20a%3A%22netty-transport-native-epoll%22) whether there is a new platform binary available.