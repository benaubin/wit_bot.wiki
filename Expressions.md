Expressions are what intents respond to. Sadly, due to a problem wit's API, you cannot add entities to expressions via the API. You must do that with their online site.

To get all the expressions of an intent:

```ruby
change_tempature_intent.expressions
```

To add an expression to an intent:

```ruby
set_tempature_intent.expressions.create "Set the temperature to 55°"

change_tempature_intent.expressions.create "Turn down the temperature by 5°"
```