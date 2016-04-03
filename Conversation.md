A conversation is a [Observable] object, which keeps track of a thread. When a message is sent to the conversation, it is first sent to the thread, then to wit.ai, then to listeners as an `:input` event. When a message is outputted, it is sent to the thread as a bot message, then to listeners as an `:output` event. For example, a [bot] will listen for these `:input` events, do things, and then send an output event. You can use the [`WitBot::Bot::Conversation::Participant` class][participant] to make listening to events easier.

To create a conversation, create an instance of `WitBot::Bot::Conversation::Base`:

```ruby
conversation = WitBot::Bot::Conversation::Base.new
```

To send a message, do:

```ruby
conversation.input "This is a cool test." # Marked as input (a user message)
conversation.output "This is a cool test." # Marked as output (a bot message)
conversation.send_message "This is a cool test." # Marked as input by default, unless 2nd arg is passed, responds to `#bot?`, and `#bot?` evaluates to true.
```


[participant]: https://github.com/penne12/wit_bot/wiki/Participant
[bot]: https://github.com/penne12/wit_bot/wiki/Bot
[Observable]: http://docs.ruby-lang.org/en/2.2.0/Observable.html