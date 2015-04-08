# StateMachine

[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/potfur/statemachine/badges/quality-score.png?b=dev)](https://scrutinizer-ci.com/g/potfur/statemachine/?branch=dev)
[![Code Coverage](https://scrutinizer-ci.com/g/potfur/statemachine/badges/coverage.png?b=dev)](https://scrutinizer-ci.com/g/potfur/statemachine/?branch=dev)
[![Build Status](https://scrutinizer-ci.com/g/potfur/statemachine/badges/build.png?b=dev)](https://scrutinizer-ci.com/g/potfur/statemachine/build-status/dev)
[![License](https://poser.pugx.org/potfur/statemachine/license.svg)](https://packagist.org/packages/potfur/statemachine)

StateMachine is an implementation of _non-deterministic finite automata_ (this can be also subsumed under _state pattern_ implementation).
In different words - machine will move [[context|Payload]] from one state to another, depending on result of executed [[commands|Commands].

StateMachine can be used to describe order & payment processing, newsletter opt-in process, customer registration - anything not trivial.
In such case order becomes [[context|Payload]], [[states|States]] represent all stages of order processing and [[commands|Commands]] will execute all those things like generating invoices, sending mails etc.

Pros:
 + improves decoupling (also decoupling from framework)
 + [[state|States]] specific behaviour is described by simple [[commands|Commands]] and not as monolithic classes,
 + [[process|Schema]] and [[states|States]] can be easily modified,
 + [[commands|Commands]] can be shared between [[states|States]], [[process|Schema]] and [[context|Payload]]

Cons:
 - scatters behaviour to other objects that are not necessary connected to [[context|Payload]]
 - can lead to code duplication
 - [[context|Payload]] can end in undefined (eg. removed) [[state|States]]
