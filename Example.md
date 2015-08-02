# Example

Example process schema used in integration tests.

![](https://github.com/potfur/statemachine/wiki/schema_integration.png)

Schema definition:

```php
$schema =    [
    'name' => 'testSchema',
    'subjectClass' => '\stdClass',
    'initialState' => 'new',
    'states' => [
        'new' => [
            'name' => 'new',
            'comment' => 'Sample comment in initial state&#10;Hover over states or arrow heads for additional info.',
            'flags' => [
                'wasNew' => true
            ],
            'events' => [
                [
                    'name' => 'goPending',
                    'comment' => 'This event will move subject to pending state if everything goes well.',
                    'targetState' => 'pending',
                    'errorState' => 'error',
                    'commands' => [function() { /* stuff */}]
                ]
            ],
        ],
        'pending' => [
            'name' => 'pending',
            'comment' => 'This is transitional state between \"new\" and \"done\".',
            'flags' => [
                'wasPending' => true
            ],
            'events' => [
                [
                    'name' => \StateMachine\Process::ON_STATE_WAS_SET,
                    'comment' => 'onStateWasSet is executed automatically state is reached.',
                    'targetState' => 'done',
                    'errorState' => 'error',
                    'commands' => [function() { /* stuff */}]
                ]
            ],
        ],
        'error' => [
            'name' => 'error',
            'comment' => 'This state is in case when transition between \"new\" and \"pending\" failed.&#10;It will try to execute command and go back to \"pending\".',
            'flags' => [
                'hadError' => true
            ],
            'events' => [
                [
                    'name' => \StateMachine\Process::ON_TIME_OUT,
                    'comment' => 'Timeouts are executed automatically when time is due.&#10;Red dashed line loops back - in case of errors.&#10;Green one - points to pending.',
                    'targetState' => 'pending',
                    'errorState' => 'error',
                    'timeout' => new \DateInterval('PT1S'),
                    'commands' => [function() { /* stuff */}]
                ]
            ],
        ],
        'done' => [
            'name' => 'done',
            'comment' => 'Done, final state, nothing to do.',
            'flags' => [
                'isDone' => true
            ],
            'events' => [],
        ]
    ]
];
```

Execution:

```php
$adapter = new ArrayAdapter($schema);
$payloadHandler = new FakePayloadHandler();
$timeoutHandler = new FakeTimeOutHandler();
$lockHandler = new FakeLockHandler();

$machine = new StateMachine($adapter, $payloadHandler, $timeoutHandler, $lockHandler);

var_dump($machine->triggerEvent('goPending', 'FakeIdentifier')); // manual trigger, stores timeout

usleep(800000); // 0.8s
var_dump($machine->resolveTimeOuts()); // no expires, nothing to do

usleep(1500000); // 1.5s
var_dump($machine->resolveTimeOuts()); // now expired
```

SVG Render:

```php
$path = '/path/to/graphviz/dot/executable';
$adapter = new \StateMachine\Adapter\ArrayAdapter($schema);
$document = (new \StateMachine\Renderer\DocumentBuilder(new \StateMachine\Renderer\Stylist(75, 'Arial')))->build($adapter);
$array = (new \StateMachine\Renderer\Renderer($path))->svg($document, 'array.svg');
echo '<object data="' . $array . '" type="image/svg+xml"></object>';
```
