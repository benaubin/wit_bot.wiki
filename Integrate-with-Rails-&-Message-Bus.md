Creating a web-based chat app is somewhat confusing to figure out, which is why I've made a wiki page about it. Yay!

If you're on Rails, and you want to make your app able to respond to messages, read on!

First, create your bot, I recommend placing it in the `app/wit_bot` directory. You'll probably want to initialize the bot with the user, to be able to access the user's data in your responses.

You'll have something like this:

```ruby
class YourBot < WitBot::Bot::Base
  intents :hello

  def initialize(conversation, user)
    super conversation
    @user = user
  end

  def on_hello(_)
    send_message "Hi #{@user.name}!"
  end
end
```

Now, let's create a model that holds a conversation. We'll take advantage of the fact that most wit_bot objects can be serialized and deserialized to a hash. We'll also be taking advantage of [`ActiveRecord::Base#serialize`][ar-serial], which allows us to store objects as json in attribute and retrieve them from the database as the object.

```ruby
class Conversation < ActiveRecord::Base
  belongs_to :user
  store :object, coder: JSON

  def object
    h = super # Get the hash from the parent method
    if h && !h.empty? # If the hash exists and is not empty,
      WitBot::Bot::Conversation::Base.from_hash h # Then create a conversation from it.
    else
      WitBot::Bot::Conversation::Base.new # Otherwise, create a new conversation.
    end
  end
  def object=(conversation)
    super conversation.as_json # Turn the conversation back into a hash.
  end
end
```

Great! Now we can use `#object` and `#object=` to store and retrieve conversation objects on our Conversation model. We'll also want to setup either a `#has_one` or `#has_many` relationship with the user (although it's recommended to use a `#has_one` to preserve state).

```ruby
class User 
  has_one :conversation, dependent: :destroy
end
```

> #### Side Note:
> If you're thinking that the conversation will take up a lot of room in your database, you are correct. You'll want to destroy inactive conversations from the database every few hours. I'll be showing you how at the end of this tutorial.

Now, let's setup a way for the server to send input and output. For this, we'll be using WitBot's `WitBot::Bot::Conversation::Participant` class, which allows us to create a listener and a speaker that participates (thus the name) in the conversation.

```ruby
class MessageBusListener < WitBot::Bot::Conversation::Participant
  attr_accessor :conversation_model, :user

  # Initialize the conversation, set the local user, and add the bot to the message
  def initialize(conversation, user)
    # Send the conversation object to the parent class
    super conversation.object

    # Set instance variables (@conversation is the actual conversation object)
    @conversation_model = conversation
    @user = user
    
    # Add the bot to the conversation
    PlanHWBot.new @conversation, @user
  end

  # A method that saves the conversation.
  def save
    @conversation_model.object = @conversation
    @conversation_model.save
  end

  class << self
    # A method to retrieve a listener from a user.
    def from_user(user)
      unless user.conversation # If the user doesn't have a conversation...
        user.conversation = Conversation.new # Create one
        user.save! # Save the user
      end
      MessageBusListener.new user.conversation, user # Create a new listener from the conversation and the user.
    end
  end

  def bot?
    false # Tell wit_bot that this class handles messages for a user.
  end

  # A method that's call on output of a message automatically by wit_bot
  def on_output(message)
    save # Once we output a message, save the user.
    msg_hash = {text: message.text, bot: message.bot?} # Create a hash to send to the user
    MessageBus.publish '/yourbotchannel', msg_hash, user_ids: [@user.id]
  end
end
```

Now, let's add a way for a user to send a message to the conversation. For this, we'll use a simple HTTP POST request, with the `:text` param used for sending the message's text. We'll be using a background job to process the message, so all this controller will do is enqueue the MessageBusJob. **Make sure to setup a route that points to this controller.**

```ruby
class MessageBusController < ApplicationController
  before_action(only: [:send_message]){ doorkeeper_authorize! } # Make sure the user is authorized (replace with your own authentication logic)
  def send_message
    MessageBusJob.perform_later current_user.id, params[:text] # Enqueue 
    head :accepted # Respond the with the HTTP Accepted status code.
  end
end
```

Now, we'll setup the job in your `app/jobs` folder. The job will retrieve the student from the database, get the MessageBusListener, and send the message as an input. WitBot will work it's magic, and send the user it's message once it's done.

```ruby
class MessageBusJob < ActiveJob::Base
  queue_as :high

  def perform(user_id, text)
    # Make sure the user still exists
    if (user = User.find_by_id user_id)
      # Get the listener
      listener = MessageBusListener.from_user user
      # And send the message
      listener.send_message text
    end
  end
end
```

Now, to use your api, send your message to your MessageBusController endpoint with the text of the message in `params[:text]`. Your message hash will be transmitted back to the client using [message_bus]. You should go to [message_bus], and setup your client based on their guides. You'll probably also need to setup a background job library, for that purpose, I recommend GitHub's [resque].

[resque]: https://github.com/resque/resque
[message-bus]: https://github.com/SamSaffron/message_bus
[ar-serial]: http://apidock.com/rails/ActiveRecord/Base/serialize/class
