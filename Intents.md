If you understand [wit][wit-guide], you might want a programmatic way to add/manage intents. wit_bot to the rescue!

wit_bot considers Wit Intents to be instances of `WitBot::WitModel::Intent`

You can create a new one like so:

```ruby
intent = WitBot::WitModel::Intent.new(id, doc: nil, metadata: nil, expressions: [], states: [])
```

Params:

|Name         |Description                              |Default      |Changeable?                  |
|-------------|-----------------------------------------|-------------|-----------------------------|
|`id`         |The name of your intent                  | required    | :heavy_multiplication_x:    |
|`states`     |States your intent acts on               | `[]`        | Only on create              |
|`expressions`|The expressions your intent responds to  | `[]`        | :heavy_check_mark: [*]      |
|`doc`        |Human readable description of your intent| nil         | :heavy_check_mark:          |
|`metadata`   |Metadata stored along the intent         | nil         | :heavy_check_mark:          |
|`meta`       |A hash containing other data for wit     | {scopes:[]} | :heavy_check_mark:          |

```ruby
intent = WitBot::WitModel::Intent.new("change_temp", doc: "Change the tempature", expressions: ["set the tempature to 50°"])
intent.create
```

You can get all the requests like this:

```ruby
WitBot::WitModel::Intent.all
```

[wit-guide]: https://wit.ai/docs/console/quickstart

[*]: https://github.com/penne12/wit_bot/wiki/Expressions