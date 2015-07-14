spinach provides a reactive API built on [[RxJava|https://github.com/ReactiveX/RxJava]]. The `DisqueReactiveCommands` interface and its sub-interfaces create an [[Observable|http://reactivex.io/RxJava/javadoc/rx/Observable.html]] for each command that should be executed. The execution is triggered in the moment of a subscription to the `Observable`.

There is a difference to the [sync](Basic usage) and [[async|Asynchronous-API]]: Commands returning a List/Collection on the sync/async API will return the element type on the reactive API. If you need a result like `List`, use the `toList` method of the `Observable`.

If not otherwise specified, `Observables` are executed on netty's NIO event loop. While this is fine for most use cases, you must not block the thread/event loop. If you need to perform blocking calls within your observable processing, please use dedicated schedulers/workers (`observeOn(Scheduler)`).


### Examples

**Basic operations**

```java
DisqueReactiveCommands<String, String> rx = client.connect().reactive();
rx.addjob("queue", "body", 1, TimeUnit.MINUTES).subscribe();
```

**Simple chaining**

```java
final DisqueReactiveCommands<String, String> rx = client.connect().reactive();
rx.getjob("queue").flatMap(new Func1<Job<String, String>, Observable<Long>>() {
    @Override
    public Observable<Long> call(Job<String, String> job) {
        return rx.ackjob(job.getId());
    }
}).subscribe();
```

