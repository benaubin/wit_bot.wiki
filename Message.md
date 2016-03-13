With wit_bot, a message is a text query that can be sent to wit.ai for processing (it's pretty much the entire purpose of wit_bot).

Create a message:

```ruby
message = WitBot::Message.new WitBot.thread, "This is a cool test.", id: SecureRandom.uuid
message = WitBot::Message.new "This is a cool test." # thread and id are by default the values I gave above
message = WitBot.thread.create_message "This is a cool test." # you can create messages off of threads
message = WitBot.create_message "This is a cool test." # Same as above.
```

Once you've done so, you can send it to wit.ai for processing:

```ruby
message.send
```

After that's done, the follow attributes are set:

```ruby
message._text #=> the text wit.ai interpreted the message as.
message.id #=> the id of the message wit.ai sent back 
message.sent #=> true
message._outcomes #=> raw outcomes
message.outcomes #=> outcomes
message.outcome #=> most probable outcome
```
