Event and Effect objects are very similar. They have different roles in a [Mobius loop](Mobius-Loop), but both are [immutable](Immutability) data objects that get passed around as messages. As a consequence, both events and effects usually get defined in the same way, and it is frequently a good idea to define them using the same pattern. In the rest of this document we refer to them collectively as **messages**.

## Different ways to define messages
From the Mobius framework’s point of view, the message types are opaque, so it's up to you to define what they are and what they mean. The sole constraint is all instances of a kind of message must have a single type that they implement. So all Events for a given loop must share a type, and all Effects must share a type.

We recommend using [enumerations with associated values](https://docs.swift.org/swift-book/LanguageGuide/Enumerations.html#ID148) to define events and effects.

Simple events/effects can be defined without associated values:
```swift
enum CounterEvents {
    case increment
    case decrement
}
```
More sophisticated events/effects may require some additional data to be useful:
```swift
enum CounterEffects {
    case reportFailure(reason: String)
}
```

That being said, any immutable type can be used to represent both events and effects.

