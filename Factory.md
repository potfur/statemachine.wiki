# Factory

State machine comes with simple factory class to hold all definitions and give quick access to them.

```php
$definition = function () {

	$adapter = new ArrayAdapter($schema);
	$payloadHandler = new MyPayloadHandler();
	$timeoutHandler = new MyTimeoutHandler();
	$lockHandler = new MyLockHandler();

	return new StateMachine($this->adapter, $this->payloadHandler, $this->timeoutHandler, $this->lockHandler);
};
	
$factory = new Factory();
$factory->register('mySchema', $definition);
```
    
After registering state machine definition in factory, its easy to trigger events/resolve timeouts:
    
```php
    $result = $factory->triggerEvent('mySchema', 'event', 'identifier);
    $result = $factory->resolveTimeouts('mySchema');
    $result = $factory->resolveTimeouts(['mySchema', 'otherSchema']);
```
