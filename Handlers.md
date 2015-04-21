# Handlers

Handlers are object that grant access to external data.
They are interfaces that connect state machine with database, handle reads/writes, allow to store timeouts and lock entities against concurrent runs. 

**Important**
State machine does not provide implementation for any of required handlers.
Handlers are storage/database/project specific and need to be implemented on your own.
All provided examples are only for explanatory purposes.  

## Payload handler

For wrapping [[context|Payload]] in payload a payload handler is used.
All payload handlers must implement `PayloadHandlerInterface` which has only two methods: `restore($identifier)` and `store(PayloadInterface $payload)`

The `restore` method get an identifier, reads corresponding entity from storage and sets it as payloads subject.
 
```php
/**
 * Restore subject by identifier and return it wrapped in payload
 *
 * @param mixed $identifier
 *
 * @return PayloadInterface
 */
public function restore($identifier)
{
	$entity = $this->repository->getById($identifier);
	return new Payload($identifier, $entity);
}
```

For saving contexts state after process run, `store` method is used - receives an instance of `PayloadInterface`.
 
```php
/**
 * Store subject from payload
 *
 * @param PayloadInterface $payload
 */
public function store(PayloadInterface $payload)
{
    $this->repository->save($payload->getSubject());
}
```

## Timeout handler

All `onTimeOut` events must store their expiration date - this happens in Timeout handlers.
All timeout handlers must implement `TimeoutHandlerInterface`.

To get all timeouts that need to be executed, `getExpired` method is called.
`getExpired` must return array of `Timeout` objects.

```php
/**
 * Return list of timeouts that need to be run
 *
 * @return Timeout[]
 */
public function getExpired()
{
    return $this->repository->getAllOlderThan(new \DateTime()); 
}
```

When timeout was executed or became redundant, state machine needs to remove it.
The `remove` method will remove passed timeout.
Since entity can have only one timeout at the same time - its identifier can be used to identify timeout.

```php
/**
 * Remove timeout
 *
 * @param Timeout $timeout
 */
public function remove(Timeout $timeout)
{
    $this->repository->removeById($timeout->getIdentifier())
}
```

To store timeouts `store` method is use - and should save passed `Timeout` class in database (or whatever storage is used)
```php
/**
 * Creates timeout
 *
 * @param Timeout $timeout
 */
public function store(Timeout $timeout)
{
    $this->repository->save($timeout);
}
```

## Lock handler

Lock handler is meant to protect entities against simultaneous runs eg. when state machine works on multiple nodes/servers.
It can be easily replaced by stub when state machine works as single process.

Just before retrieving payload, a lock for identifier is created - this means that entity with this id is locked and should be skipped because other state machine instance works on it.
When process run is ends lock is removed.


To lock entities the `lock` method is used - it receives entity identifiers.
Should also store date when lock was created - so if something goes wrong, old locks can be automatically removed.

```php
/**
 * Add lock for set identifier
 *
 * @param string $identifier
 */
public function lock($identifier)
{
	$this->repository->insert($identifier, new \DateTime());
}
```

Releasing lock looks similar, is done via `release` method.

```php
/**
 * Release lock for identifier
 *
 * @param string $identifier
 */
public function release($identifier)
{
	$this->repository->removeById($identifier);
}
```

To check if entity is locked, `isLocked` method is executed, also with entity identifier.

```php
/**
 * Check if identifier is locked
 *
 * @param string $identifier
 *
 * @return bool
 */
public function isLocked($identifier)
{
	return (bool) $this->repository->count($identifier);
}
```


To remove old locks `releaseTimedOut` method is used.
All locks older than passed `\DateInterval` should be removed.
 
```php
/**
 * Release locks older than now minus passed interval
 *
 * @param \DateInterval $interval
 */
public function releaseTimedOut(\DateInterval $interval)
{
	$this->repository->removeByDate((new \DateTime())->sub($interval));
}
```
