# Events

When context should change its state an event must be triggered triggered.
It can be triggered manually, by timeout or when context reaches certain state. 

Each event holds information about all the stuff that needs to be done, and what to do when error occurs.

All events are described by set of properties:

 * `name` - Event name and its identifier. Name must be unique within state - this is the name that will be used to trigger events.
 There are two special names that define how event is treated: `onStateWasSet` and `onTimeout` described below.

 * `commands` - List of `callables` - [[commands|Commands]] - that will be executed when event is triggered.
 If all commands were executed successfully (all returned `true`), state machine will move context to _targetState_.
 But when command fails (returns `false`) - context will be moved to _errorState_.
 Also, when state is not defined - nothing happens - context stays at current state.

 * `targetState` - Tells where context should go when everything is OK - when all commands were executed successfully.

 * `errorState` - Tells where context should go when command fails - returns `false`.

 * `timeout` - Attribute required by `onTimeout` event, defines when event times out.

 * `comment` - Optional string attribute that can hold additional information, eg. description. 

```php
[
    'name' => 'goPending',
    'targetState' => 'pending',
    'errorState' => 'error',
    'commands' => [
        function() { .. },
        function() { .. }
    ]
]
```

## onStateWasSet

`onStateWasSet` is a special event triggered/executed each time context enters state.
This means that if `onStateWasSet` has targetState/errorState attribute it can push context to next state automatically.

## onTimeout

`onTimeout` is another special event. When context enters state, state machine check if there is `onTimeout` event - if there is, this event will be triggered after set interval (or set at set date).
This allows for creating events that are executed periodically, at certain date or have time limit.

Timeout can be defined as:
 * integer to represent number of seconds
 * [ISO 8601 duration](http://en.wikipedia.org/wiki/ISO_8601#Durations), eg `PT10S`
 * `\DateInterval` and it will be executed at them moment when context entered state + interval value,
 * `\DateTime` instance - this means it will be executed after set date (latency depends on how often [[StateMachine::resolveTimeouts|StateMachine]]` is called).
 * anything else will be treated as [datetime format](http://php.net/manual/en/datetime.formats.php) 

## Triggering events

In most cases events are triggered manually by calling `triggerEvent` method from controllers, services etc.

```php
$machine = new StateMachine($adapter, $payloadHandler, $timeoutHandler, $lockHandler);
$machine->triggerEvent('event', 'identifier');
```

Or trough factory:

```php
$factory->triggerEvent('mySchema', 'event', 'identifier);
```

But to trigger `onTimeout` events different method needs to be called - `resolveTimeouts`.
Usually for that a cron job is defined, that executes this command every minute or so.

```php
$machine = new StateMachine($adapter, $payloadHandler, $timeoutHandler, $lockHandler);
$machine->resolveTimeouts();
```

And factory way:

```php
$result = $factory->resolveTimeouts('mySchema');
$result = $factory->resolveTimeouts(['mySchema', 'otherSchema']);
```
