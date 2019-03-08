Just as Events and Effects, Model objects are opaque to the Mobius framework itself. They should be immutable, but other than that they can be anything.

Since the update function in Mobius represents state transitions in a state machine, it’s natural to see the model as representing the current state of that machine. When defining a model for the state machine, a spectrum of approaches is available to us, ranging from a strict finite-state-machine approach, to a more loosely defined “put everything in a bucket” approach.

### Mutually exclusive cases for all states
If we want our model to accurately reflect the underlying finite-state machine it should be composed of mutually exclusive cases for each state.

Let's draft a small example of this using enumerations with associated values:
```swift
enum Model {
    case waitingForData
    case loaded(data: String)
    case error(message: String)
}
```
As you see, the `data` field only exists in the `loaded` case, so you don’t have to unwrap an optional to access it, because you will only be in the `loaded` case if `data` is non-nil. This approach is perfect for small loops with few states, or when you want to be assured that all corner cases are covered.


However, there are some drawbacks to this approach, particularly when there are many states that start overlapping. For example, if there is an “offline” state, you might want to distinguish offline-but-no-data from offline-but-with-data ‒ this quickly leads to an explosion of the number of states and state transitions that must covered, and you might end up with plenty of boilerplate just to copy data from one state to another.

### All states use the same class
This approach is on the other end of the spectrum compared to the previous one. You use flags to keep track of whether data is loaded, etc., and store everything at the object’s “top level”.

Let’s use a struct for this example, and let’s include offline as an extra flag, too:
```swift
struct Model {
    let loaded: Bool
    let error: Bool
    let offline: Bool

    let data: String?
    let errorMessage: String?
}
```

> Note: You might end up with a lot fields that can be `nil`. There can also be invalid state combinations (in the case above, both loaded and error can be true at the same time), or cases with both data and an error message. This is of course an exaggerated case, but when you approach this end of the spectrum, you might get more special cases that must be handled carefully.

This kind of model tends to be easier to modify than the previous approach when requirements change and new states are required, and it is a lot easier to create new versions of model objects from old ones, especially if you use `AutoValue`'s `toBuilder()` in Java.

It is often advantageous to start with this kind of model, as it is the most straightforward one to create and the easiest one to evolve as requirements change.

### Hybrid approach
One good way to gain the conveniences of a single model, but still avoid invalid states, is to borrow some ideas from both previous approaches and go for a hybrid solution.

The first model provided a good way to deal with the regular states, and it was its offline scenario that messed things up. So instead of duplicate all states of the first model, let’s combine the first approach with the second one:

```swift
enum LoadingState {
    case waitingForData()
    case loaded(data: String)
    case error(message: String)
}

struct Model {
    let offline: Bool
    let loadingState: LoadingState
}
```

Now it’s possible to be both loaded and offline at the same time! We’ve combined two state machines by putting them next to each other ‒ one keeps track of data loading, and the other keeps track of whether you’re offline. Also, this approach scales up to multiple parallel state machines, or even state-machines-within-state-machines.

Note that this isn’t necessarily a perfect model: for example, maybe the waiting-for-data and offline states are incompatible. If it’s really important for you to deal with this state in the model, you’d have to go for something a bit more like the first approach, but if it’s just a single combination that is troublesome now, the hybrid solution is often a worthwhile trade-off.

The hybrid provides a more flexible model that is easier to modify when requirements change, and you’re still avoiding most edge cases (for example, in this version data is never `nil`, and you can’t have both data and an error message).

## Some useful tricks for model objects (Swift)
Since model objects are supposed to be immutable, you need to create new ones whenever you want to change anything. Since this will be a common occurrence, and you want code to be easy to read, you should create helper methods to carry out these changes. In this section we will look at some ways you can do this.

Let’s imagine we have a Model for a todo-list. It might look something like this:

```swift
struct Task {
    let description: String
    let isComplete: Bool
}

struct Model {
    enum Filter {
      case all
      case incomplete
      case complete
    }

    let tasks: [Task]
    let filter: Filter
}
```

Changing things in the Model can be quite tedious if we just use the struct's initializer.
Instead, we recommend creating a function for the specific thing you want to change.

Say you want to update the `filter`, you could write the following:
```swift
private extension Model {
    func withFilter(filter: Filter) -> Model {
        return Model(tasks: self.tasks, filter: filter)
    }
}
```
Writing one function for each field can be quite tedious, and it can introduce many of the same coupling issues that just using the initializer directly introduced. We therefore often re-factor to the more general form:
```swift
private extension Model {
    func withChanges(tasks: [Task]? = nil, filter: Filter? = nil) -> Model {
        return Model(tasks: tasks ?? self.tasks, filter: filter ?? self.filter)
    }
}
```
> Pitfall! This method would not work for fields which are optional in your model if you wanted to explicitly set them to `nil` - In that case it would just fall back to its old value. In general, we often recommend not using optionals in your models since it often is unclear what the `nil` case signifies. You should prefer more descriptive `enum`s instead.

Regardless of which solution you go with, it is useful to such details private and to only let them be accessed by your update function, since it is the only thing which should be concerned with changing the model.

### A note on `var`
It is possible to write models with `var` references to all fields:
```swift
struct Model {
    var a: A
    var b: B
    var c: C
    ...
}
```
This issue is that the mutability of the fields of the model is now determined by the context they are in. This model is safe to use in Mobius (and in general) if it is a `struct`. However, it would not be safe to use if it were a `class`. Consumers of our model should not need to know about such details, and we should be free to change between reference and value semantics at will (such a change would likely be done for performance reasons).

Also, `let` allows you to clearly express your intention that this is something which will not change, which can help make your code more readable.
