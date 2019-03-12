So far, we’ve started the loop in the following manner:

```swift
let loop: MobiusLoop<MyLoopTypes> =
    Mobius.loop(update: update, effectHandler: effectHandler)
        .start(from: 2);
```

This means providing only the mandatory parameters (an Update function and an Effect handler) of a `MobiusLoop`, and using default values for the rest. This section describes what the optional parameters are and how to configure them.

Previously, we've immediately started the loop by the call to `start(from: ...)`. If we don't call it, we instead get a [`Mobius.Builder<MyLoopTypes>`](../blob/master/MobiusCore/Source/Mobius.swift#L37):
```swift
let loopBuilder: Mobius.Builder<MyLoopTypes> = Mobius
    .loop(update: update, effectHandler: effectHandler)
```

Here's what you can configure in `Mobius.Builder` - details of each item are described below:

```swift
let loopBuilder: Mobius.Builder<MyLoopTypes> = Mobius
    .loop(update: update, effectHandler: effectHandler)
    .withInitiator(initiator)
    .withEventSource(eventSource)
    .withEventSource(eventSource)
    .withEventQueue(eventQueue)
    .withEffectQueue(effectQueue)
    .withLogger(ConsoleLogger<MyLoopTypes>(tag: "...")) // Console logger can be found in MobiusExtras
    .start(from: model)
```

### `withInitiator(...)`
An initiator function resembles an update function, but it is only executed once when the loop starts (read in the [concepts guide about init](Concepts#init-function) for details on why you might want to have such a function). The differences to update are that the initiator doesn't take an event (you could say there is an implicit "the loop is starting" event) and that it returns a First instead of a Next. A First must contain a model, but apart from that the two classes are the same.

### `withEventSource(...)`
The `EventSource` of your program is supposed to be used for external events (see [Events in depth](Event) for more details). If you have multiple external event sources, they must be merged into a single EventSource before being hooked with with Mobius.

Consider an event source as an effect handler without incoming effect objects and that it just emits events on its own. Basically an event source lets the loop listen to external signals, for example network connectivity changes or timer ticks. UI events should not be sent to the loop via the event source, but instead from the outside of the loop through `MobiusLoop.dispatchEvent()`. It is possible to send UI events through an event source, and once an event reaches the update function there is no difference between the origins of the events. However avoid sending UI events through the event source, as it is intended for external events only.

You must be careful if you implement the `EventSource` interface directly. It has the same requirements as effect handlers, that is, it must release resources and stop emitting events when it is disposed.

### `withLogger(...)`
The `MobiusLoop.Logger` interface enables you to inspect what the init and update functions are doing. Every event, effect, and model change in the loop will go through the logger, so if there are any issues with your loop, the logs tells you what state the loop was in when the problem happened, and how it got there. Because of the usefulness of loggers, we recommended that you always set one in debug builds. The `MobiusExtras` package contains a readymade logger called `ConsoleLogger`.

### `withEventQueue(...)` / `withEffectQueue(...)`
Mobius uses `DispatchQueue`s to execute work on different threads. A `MobiusLoop` has two of these internally: one for events (for example, the thread that runs the update function) and one for effects (for example, the thread that sends effects to the effect handler). Usually you don't need to override this, but it can be useful in integration tests to use synchronous queues.
