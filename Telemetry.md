You can use the [Telemetry](https://hex.pm/packages/telemetry) library with the following two modules to instrument command dispatch and recorded events in Commanded apps.

- [Commanded middleware](https://gist.github.com/slashdotdash/6c0f1dbdf40a2628fa4d8fc13c388762) to instrument the command dispatch pipeline with `:telemetry` events.
- [Commanded event handler](https://gist.github.com/slashdotdash/f3cdb234527ae27bb0ca28407882c871) to produce `:telemetry` events for each recorded event. 

Read more: [Telemetry for Elixir applications built with Commanded](https://10consulting.com/2019/05/03/telemetry-for-elixir-applications/)
