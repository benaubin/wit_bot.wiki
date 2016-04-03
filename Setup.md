You can use this code to setup the gem:

```ruby
WitBot.configure do |c|
  # Set your access token here. We recommend using the ENV variable for security reasons.
  c.token = ENV['WIT_ACCESS_TOKEN']
end
```

Or, if you're on rails, create the initializer:

    $ rails g wit_bot:setup