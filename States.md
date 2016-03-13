States are normally controlled by other objects but are available in memory.

For a list of states that have been used:

```ruby
WitBot::State.all
```

This is probably more useful after loading all intents, which causes all scopes to be loaded:

```ruby
WitBot::WitModel::Intent.all
```