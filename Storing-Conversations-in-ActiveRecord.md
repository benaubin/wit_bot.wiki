Let's create a model that holds a conversation. We'll take advantage of the fact that most wit_bot objects can be serialized and deserialized to a hash ([more details][wit_bot-hash]). We'll also be taking advantage of [`ActiveRecord::Base#serialize`][ar-serial], which allows us to store objects as json in attribute and retrieve them from the database as the object.


> #### Side Note:
> If you're thinking that storing conversations will take up a lot of room in your database, you are correct. You'll want to destroy inactive conversations from the database every few hours. Here's the [guide][clear-conversations] on setting up a job to clear old conversations with [Clockwork].

You can use the generator (both commands are equivalent), or do it manually with the guide.

## Generator

    $ rails generate wit_bot:model
    $ rails generate wit_bot:model User

## Guide

Create the migration...

    $ rails g migration CreateConversations object:text user:references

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

And you're done! Yay!

[clockwork]: https://github.com/tomykaira/clockwork
[clear-conversations]: https://github.com/penne12/wit_bot/wiki/Clear-Old-Conversations-in-ActiveRecord-with-Clockwork-and-ActiveJob
[wit_bot-hash]: https://github.com/penne12/wit_bot/wiki/To-and-From-Hash
[ar-serial]: http://apidock.com/rails/ActiveRecord/Base/serialize/class