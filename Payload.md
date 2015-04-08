# Payload

Payload is a for of container that wraps context subject.
It also holds additional information:

 * subject identifier - usually it's database ID,
 * current state name,
 * flags, that can be accessed by their name
 * run history,
 * subject - element that payload wraps

Each time that [[event|Events]] is triggered and commands are executed - payload is passed to each command as argument. 

Payload implements `PayloadInterface`
