We'll want to make sure that old conversations are removed from the database to conserve space. By that point, the user probably won't expect context to be saved.

I use [squeel] for SQL queries - but it's not required. My example won't work without it, but it's somewhat simple to replace it with a normal query.

Read [clockwork]'s guide, and make sure you have a solution for running it in production (it doesn't run alongside your app, but instead in it's own process).

You should make sure that you have a good solution for running jobs in the background. I recommend GitHub's [resque].

## Generator

    $ rails generate wit_bot:clear_conversations_job

## Guide

First, let's create the job. It doesn't need a high priority in resque, so `queue_as` should be `:low`. All that the job needs to do is find all conversations not updated since last 4 hours ago, and destroy them all.

```ruby
class ClearConversationsJob < ActiveJob::Base
  queue_as :low

  def perform
    # Find all conversations not updated in the last 4 hours, and destroy them.
    Conversation.where{ updated_at <= 4.hours.ago }.destroy_all
  end
end
```

Now, you'll want to install the [clockwork] gem (unless you already have job scheduler, in which case, by all means, use that one). Add this to your Gemfile, and `bundle`.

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

Yay! Old conversations will be cleared every hour!

[resque]: https://github.com/resque/resque
[clockwork]: https://github.com/tomykaira/clockwork
[squeel]: https://github.com/activerecord-hackery/squeel