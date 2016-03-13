If you understand [wit][wit-guide], you might want a programmatic way to add/manage intents. wit_bot to the rescue!

wit_bot considers Wit Intents to be instances of `WitBot::WitModel::Intent`

You can create a new one like so:

```ruby
intent WitBot::WitModel::Intent.new(id, doc: nil, metadata: nil, expressions: [], states: [])
```

Params:

|Name         |Description                              |Default   |
|-------------|-----------------------------------------|----------|
|`id`         |The name of your intent                  | required |
|`states`     |States your intent acts on               | `[]`     |
|`expressions`|The expressions your intent responds to  | `[]`     |
|`doc`        |Human readable description of your intent| N/A      |


[wit-guide]: https://wit.ai/docs/console/quickstart