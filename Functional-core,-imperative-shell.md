The [functional core, imperative shell](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell) architecture is how I recommend using Commanded.

[Aggregates](https://hexdocs.pm/commanded/aggregates.html) and [process managers](https://hexdocs.pm/commanded/process-managers.html) are the building blocks which are used to host the functional core. These are where you write pure functions:

- Aggregate:
  - `f(state, command) => list(events)`
  - `f(state, event) => state`

- Process Manager:
  - `f(state, event) => list(commands)`
  - `f(state, event) => state`

Decisions are always recorded as domain events (as an immutable list of domain-specific facts).

Commanded provides the imperative shell to host the above pure functions in GenServer processes and takes care of all IO, such as fetching and persisting events.

[Event handlers](https://hexdocs.pm/commanded/events.html#event-handlers) are used for side-effects where impure functions can be implemented which react to events and call out to the external world. This could be sending an email, interfacing with a payment gateway, or updating a read-only projection of an aggregate’s events. They can also feed back into the functional core by sending commands to aggregates.

One benefit of the above approach is that aggregates (containing your business logic) can be tested free from any IO concerns as:

1. Given: initial event(s)
2. When: command
3. Expect: resultant event(s)

Use [`Commanded.AggregateCase`](https://github.com/commanded/commanded/blob/master/test/support/aggregate_case.ex) is a helper you can use to implement tests following the above style.