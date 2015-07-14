Redis supports 400+ commands. These commands are grouped within multiple interfaces.

## API Matrix

| Type             | Stateful           | Sync               | Async              | Reactive           |
| ---------------- |:------------------:|:------------------:|:------------------:|:------------------:|
| Disque           | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |


**Legend**

* :white_check_mark: Available
* :no_entry: No/Not applicable
* :clock1: Not yet


## Synchronous

### Complete API
* [DisqueCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/sync/RedisCommands.html)

### Segregated API
* [DisqueJobCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/sync/DisqueJobCommands.html)
* [DisqueQueueCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/cluster/api/sync/DisqueQueueCommands.html)
* [DisqueServerCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/sync/DisqueServerCommands.html)

## Asynchronous
### Complete API
* [DisqueAsyncCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/async/DisqueAsyncCommands.html)

### Segregated API
* [DisqueJobAsyncCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/async/DisqueJobAsyncCommands.html)
* [DisqueQueueAsyncCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/cluster/api/async/DisqueQueueAsyncCommands.html)
* [DisqueServerAsyncCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/async/DisqueServerAsyncCommands.html)

## Reactive
### Complete API
* [DisqueReactiveCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/rx/DisqueReactiveCommands.html)

### Segregated API
* [DisqueJobReactiveCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/rx/DisqueJobReactiveCommands.html)
* [DisqueQueueReactiveCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/cluster/api/rx/DisqueQueueReactiveCommands.html)
* [DisqueServerReactiveCommands](http://spinach.paluch.biz/apidocs/biz/paluch/spinach/api/rx/DisqueServerReactiveCommands.html)


The grouping is similar to the Disque command grouping.
All interfaces operate on a [Stateful Connection](Stateful-connections). You can obtain a different API for the same physical connection without the need to create a new connection Call `getConnection().sync()` to obtain the sync API or `getConnection().async()` (except pooled connections). 