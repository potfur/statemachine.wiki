# States

State machine schema consists from states and transitions - paths binding states together.
Each state can be treated moment, place when state machine awaits certain action, some kind of event that will push context to next state.

States are described as set of properties, but the most important is unique name - it identifies state in whole [[schema|Schema]]. 
Other properties are:

 * `events` - collection of [[events|Events]] - that are actions that will move context to different state,
 * `flags` - collection of [[flags|#Flags]] - markers, values that can be carried by [[payload|Payload]] trough whole process
 * `comment` a string, [[comment|Renderer#comment]] - optional string attribute that can contain description etc.

When context moves to next state - its name is passed to payload and if context subject implements `StateAwareInterface` also to it.
Moving to next state - changes its name in payload.
 
## Flags

Flags are simple key - value pairs that can be gathered trough process.
Each time payload reaches state with flags, flags are passed to payload and if context subject implements `FlagAwareInterface` also to it.

Unlike state, context can have multiple flags and they are not lost between states (this actually depends if and how `FlagAwareInterface` was implemented).
