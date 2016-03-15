A participant observes a [conversation], and has some other methods to make interacting with a [conversation] easier.

It doesn't do much on its own, and as such, should be used as a parent to other classes.

To create a Participant, you just extend from `WitBot::Bot::Conversation::Participant`. For this example, let's create a user.

```ruby
class User < WitBot::Bot::Conversation::Participant

end
```

Now, let's add a method for output, and print it to the console.

```ruby
class User < WitBot::Bot::Conversation::Participant
  def on_output(message)
    puts "Output: #{message.text}"
  end
end
```

But this user is a human - not a bot - let's make sure their messages are processed and treated as input. To do this, we can override the `#bot?` method to `false`.

```ruby
class User < WitBot::Bot::Conversation::Participant
  def bot?
    false
  end
  def on_output(message)
    puts "Output: #{message.text}"
  end
end
```

Now, let's initialize the participant, just pass it a [conversation]:

```ruby
user = User.new conversation
```

To send a message as the user, just call `#send_message`:

```ruby
user.send_message
```

[conversation]: https://github.com/penne12/wit_bot/wiki/Conversation