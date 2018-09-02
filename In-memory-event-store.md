Commanded provides an in-memory event store implementation, for **test use only**, in the module `Commanded.EventStore.Adapters.InMemory`. This is a transient event store without persistence.

### Configuration

Ensure you configure the in-memory adapter in your environment config file, `config/test.exs`:

```elixir
config :commanded,
  event_store_adapter: Commanded.EventStore.Adapters.InMemory
```

You will need to start the in-memory event store in your `test/test_helper.exs` file:

```elixir
alias Commanded.EventStore.Adapters.InMemory
alias Commanded.Serialization.JsonSerializer

{:ok, _pid} = InMemory.start_link(serializer: JsonSerializer)

ExUnit.start()
```

### Usage

#### ExUnit case template

You can use ExUnit's case template feature to restart the in-memory event store for each test run. This will prevent one test from affecting another.

```elixir
defmodule InMemoryEventStoreCase do
  use ExUnit.CaseTemplate

  setup do
    {:ok, event_store} = Commanded.EventStore.Adapters.InMemory.start_link()

    Application.ensure_all_started(:my_app)

    on_exit fn ->
     Application.stop(:my_app)

      shutdown(event_store)
    end

    :ok
  end

  def shutdown(pid) when is_pid(pid) do
    Process.unlink(pid)
    Process.exit(pid, :shutdown)

    ref = Process.monitor(pid)
    assert_receive {:DOWN, ^ref, _, _, _}, 5_000
  end
end
```

Note that your own application must be started and stopped after/before the event store. Replace `:my_app` in the above ExUnit case template with the name of your own application.

Use the `InMemoryEventStoreCase` module within any test files that need to use the event store.

```elixir
defmodule ExampleTest do
  use InMemoryEventStoreCase

  # ... your tests
end
```

#### Running your tests

Use the `--no-start` flag to run the tests without starting your application supervisor:

```console
mix test --no-start
```

You can configure a mix alias to do this for you:

```elixir
defmodule MyApp.Mixfile do
  defp aliases do
    [
      "test": ["test --no-start"],
    ]
  end
end
```

Then you can run `mix test` as usual.