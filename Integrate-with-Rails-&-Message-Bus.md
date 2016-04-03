Creating a web-based chat app is somewhat confusing to figure out (even with wit.ai), which is why I've made a wiki page about it. Yay!

First, you should familiarize yourself both with wit.ai's concepts, and the concepts in wit_bot, including [bots] and [conversations].

If you're on Rails, and you want to make your app able to respond to messages, read on! You'll learn a lot about how wit_bot works.

If you don't feel like learning, you can run the generators. This doesn't include [the job to clear old conversations](#clear-conversations-job), though. Each set of generators below are equivalent.

To generate the model:

    $ rails generate wit_bot:model
    $ rails generate wit_bot:model User

To generate the message_bus listener:

    $ rails generate wit_bot:message_bus BotName
    $ rails generate wit_bot:message_bus BotName User
    $ rails generate wit_bot:message_bus BotName User /witbot

First, create your bot, I recommend placing it in the `app/wit_bot` directory. You'll probably want to initialize the bot with the user, to be able to access the user's data in your responses.

You'll need the [message_bus] gem for this tutorial. Add it to your `Gemfile`, and `bundle`.

```ruby
# For messages
gem 'message_bus', '~> 2.0.0.beta.5'
```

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

Now, let's create a model that holds a conversation. We'll take advantage of the fact that most wit_bot objects can be serialized and deserialized to a hash ([more details][wit_bot-hash]). We'll also be taking advantage of [`ActiveRecord::Base#serialize`][ar-serial], which allows us to store objects as json in attribute and retrieve them from the database as the object.

Create the migration...

    $ rails g migration CreateConversations object:text

...and the model:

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

Great! Now we can use `#object` and `#object=` to store and retrieve conversation objects on our Conversation model. We'll also want to set up either a `#has_one` or `#has_many` relationship with the user (although it's recommended to use a `#has_one` to preserve state).

```ruby
class User 
  has_one :conversation, dependent: :destroy
end
```

> #### Side Note:
> If you're thinking that the conversation will take up a lot of room in your database, you are correct. You'll want to destroy inactive conversations from the database every few hours. I'll be showing you how at the end of this tutorial.

Now, let's setup a way for the server to send input and output. For this, we'll be using WitBot's [`WitBot::Bot::Conversation::Participant`][participant] class, which allows us to create a listener and a speaker that participates (thus the name) in the conversation.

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
    YourBot.new @conversation, @user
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
    MessageBus.publish '/yourbotchannel', msg_hash, user_ids: [@user.id] # Send the message to the user.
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

And... boom! Your bot can now accept and respond to messages! Awesome!

<a id="clear-conversations-job">
But first, We'll want to make sure that old conversations are removed from the database to conserve space. By that point, the user probably won't expect context to be saved.
</a>

I use [squeel] for SQL queries - but it's not required. My example won't work without it, but it's somewhat simple to replace it with a normal query.

```ruby
class ClearConversationsJob < ActiveJob::Base
  queue_as :low

  def perform
    # Find all conversations not updated in the last 4 hours, and destroy them.
    Conversation.where{ updated_at <= 4.hours.ago }.destroy_all
  end
end
```

Now, you'll want to install the [clockwork] gem (unless you already have job scheduler, in which case, by all means, use that one). Add this to your gem file, and `bundle`.

```ruby
# For scheduled jobs
gem 'clockwork', '~> 1.2.0'
```

In the root of your project, create a `clock.rb` file, and set it to run the ClearConversationsJob every hour:

```ruby
require 'clockwork'

require_relative 'config/boot'
require_relative 'config/environment'

module Clockwork
  every(1.hour, 'Clear Old Conversations') { ClearConversationsJob.perform_later }
end
```

And run it:

```bash
$ clockwork clock.rb
```

You're done. You've made it so that your app can accept a message, create a response, and send it back to the user. Awesome! You should give yourself a pat on the back.

**What's next?**

- Setup your client: Send an ajax request to your MessageBusController endpoint with the text of the message in `params[:text]`. Your message hash will be transmitted back to the client using [message_bus]. You should go to 
[message_bus], and setup your client based on their guides.
- You should setup a background job library if you don't already have one, for that purpose, I recommend GitHub's [resque]. 
- Read [clockwork]'s guide, and make sure you have a solution for running it in production (it doesn't run alongside your app, but instead in it's own process).

[wit_bot-hash]: https://github.com/penne12/wit_bot/wiki/To-and-From-Hash
[bots]: https://github.com/penne12/wit_bot/wiki/Bot
[conversations]: https://github.com/penne12/wit_bot/wiki/Conversation
[participant]: https://github.com/penne12/wit_bot/wiki/Participant
[clockwork]: https://github.com/tomykaira/clockwork
[squeel]: https://github.com/activerecord-hackery/squeel
[resque]: https://github.com/resque/resque
[message_bus]: https://github.com/SamSaffron/message_bus
[ar-serial]: http://apidock.com/rails/ActiveRecord/Base/serialize/class
