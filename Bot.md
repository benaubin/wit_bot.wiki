Bots are cool - they listen for input in the form of messages from conversations, and then output text back to the user. 

Let's make a bot that agrees with the user. I'll be using this [wit app], although you could set one up for youself.

1. Let's create the class. It should extend from `WitBot::Bot::Base`:

    ```ruby
    class Bot < WitBot::Bot::Base
    end
    ```

2. Now, let's have the bot listen to intents. Let's use the `:Test` intent I setup

    ```ruby
    class Bot < WitBot::Bot::Base
      intents :Test
    end
    ```

3. To accept this intent, we just create a method, interprating the message:

    ```ruby
    protected
    def on_Test(message)
      outcome = message.outcome

      thing = outcome.entities["thing"]
      adjective = outcome.entities["adjective"]

      msg = "Yup, that #{thing || 'thing'} is #{adjective || 'a word'}."
    end
    ```

4. To output that message, just call `#output`

    ```ruby
   def on_Test(message)
      outcome = message.outcome

      thing = outcome.entities["thing"]
      adjective = outcome.entities["adjective"]

      msg = "Yup, that #{thing || 'thing'} is #{adjective || 'a word'}."
      output msg
    end
    ```

5. Now, send a message like this:

    ```ruby
    conversation.send_message "This is a cool test."
    ```

You can check out the [example] for more info.

[example]: https://github.com/penne12/wit_bot/blob/master/examples/bot.rb
[wit app]: https://wit.ai/penne12/WitBot-Tester