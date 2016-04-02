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
```

Now, let's add a way for a user to send a message to the conversation. For this, we'll use a simple HTTP POST request, with the `:text` param used for sending the message's text. We'll be using a background job to process the message, so all this controller will do is enqueue a message:

```ruby
class MessageBusController < ApiController
  before_action(only: [:send_message]){ doorkeeper_authorize! } # Make sure the user is authorized (replace with your own authentication logic)
  def send_message
    MessageBusJob.perform_later current_user.id, params[:text] # Enque 
    head :accepted
  end
end
```

[ar-serial]: http://apidock.com/rails/ActiveRecord/Base/serialize/class
