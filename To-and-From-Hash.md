Most wit_bot objects can be converted to a hash to be stored for later use, and then back into the original object.

This is extremely useful if you are using messages that come to you via webhooks, where you can't easily have an in-memory representation of every message or thread (although entities, intents, and states are stored in memory).

Objects that are convertible to a hash respond to `#to_hash`. Although the object itself is hashed, the hash may include other Objects. You can use ActiveSupport's `#as_json` method to recursively convert the object into a hash. 

Let's convert a thread to a JSON-compatible object with ActiveSupport's `#as_json`:

```ruby
hashed_thread = thread.as_json
```

Now, to convert it back to a thread, just call `WitBot::MessageThread#from_hash`:

```ruby
WitBot::MessageThread.from_hash hashed_thread
```

**Pro-Tip:** The `#metadata` object on threads is never sent to wit.ai - It's extremely useful to store information alongside the thread when encoded to a hash.

Here's an [example using conversations][conversation-example], and [another with conversations and bot messages][example-with-bot].

[conversation-example]: https://github.com/penne12/wit_bot/blob/master/examples/hash.rb
[example-with-bot]: https://github.com/penne12/wit_bot/blob/master/examples/hash_with_bot.rb
