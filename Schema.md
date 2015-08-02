# Schema / Process

Schema defines whole process, all [[states|States]], [[events|Events]] that bind them and [[commands|Commands]] that define behaviour.

Adapters convert custom formats to object aggregate - `Process` contains `State` instances.
States may contain multiple `Event` objects, and those contain callable commands and information where to go when commands are executed successfully and where when they fail.
 
By default, state machine comes with `ArrayAdapter` that converts PHP array into process aggregate.
Located below is schema of sample order processing - as rendered graph and as definition for `ArrayAdapter`
By default: 
 * states are represented by gray ellipses,
 * green are `targetState` paths/edges,
 * red are `errorState` paths/edges,
 * small blue text in states are `flags`

![](https://github.com/potfur/statemachine/wiki/schema_order.png)

```php
$schema = [
    'name' => 'testSchema',
    'subjectClass' => '\stdClass',
    'initialState' => 'new',
    'states' => [
        [
            'name' => 'new',
            'events' => [
                [
                    'name' => 'process',
                    'targetState' => 'checkWarehouse',
                ]
            ],
        ],
        [
            'name' => 'checkWarehouse',
            'events' => [
                [
                    'name' => \StateMachine\Process::ON_STATE_WAS_SET,
                    'targetState' => 'awaitingPayment',
                    'errorState' => 'productMissing',
                ]
            ]
        ],
        [
            'name' => 'productMissing',
            'events' => [
                [
                    'name' => 'customerResigns',
                    'targetState' => 'canceledByCustomer',
                ],
                [
                    'name' => 'orderChanged',
                    'targetState' => 'checkWarehouse',
                ]
            ]

        ],
        [
            'name' => 'awaitingPayment',
            'events' => [
                [
                    'name' => 'paymentReceived',
                    'targetState' => 'processing',
                ],
                [
                    'name' => 'paymentDenied',
                    'targetState' => 'canceledByShop',
                ],
                [
                    'name' => \StateMachine\Process::ON_TIME_OUT,
                    'timeout' => new \DateInterval('P14D'),
                    'targetState' => 'canceledByShop',
                ]
            ]
        ],
        [
            'name' => 'processing',
            'events' => [
                [
                    'name' => 'shipping',
                    'targetState' => 'shipped',
                    'errorState' => 'processing',
                ],
            ]
        ],
        [
            'name' => 'shipped',
            'events' => [
                [
                    'name' => \StateMachine\Process::ON_TIME_OUT,
                    'timeout' => new \DateInterval('P31D'),
                    'targetState' => 'finished',
                ],
                [
                    'name' => 'refund',
                    'targetState' => 'refund',
                ],
            ]
        ],
        [
            'name' => 'refund',
            'flags' => [
                'wasRefunded' => 'TRUE'
            ],
            'events' => [
                [
                    'name' => 'wrongProduct',
                    'targetState' => 'checkWarehouse',
                ],
                [
                    'name' => 'canceled',
                    'targetState' => 'canceledByCustomer',
                ]
            ]
        ],
        [
            'name' => 'finished',
        ],
        [
            'name' => 'canceledByCustomer',
            'events' => [
                [
                    'name' => \StateMachine\Process::ON_STATE_WAS_SET,
                    'targetState' => 'finished',
                ]
            ]
        ],
        [
            'name' => 'canceledByShop',
            'events' => [
                [
                    'name' => \StateMachine\Process::ON_STATE_WAS_SET,
                    'targetState' => 'finished',
                ]
            ]
        ]
    ]
];
```

## Adapters

State machine comes with array adapter - class that converts above schema into process aggregate.

```
$adapter = new ArrayAdapter($schema);
```

If other format is needed, eg. YAML or XML - an adapter implementing `AdapterInterface` needs to be written. 
