### Rails

In Rails, all uncaught exceptions will be automatically reported.

You'll still want to ensure you've disabled anything that would prevent errors from being propagated to the ```Raven::Rack``` middleware, like ```ActionDispatch::ShowExceptions```:

```ruby
config.action_dispatch.show_exceptions = false # this is the default setting in production
```

If you have added items to [Rails' log filtering](http://guides.rubyonrails.org/action_controller_overview.html#parameters-filtering), you can also make sure that those items are not sent to Sentry:

```ruby
# in your application.rb:
config.filter_parameters << :password

# in an initializer, like sentry.rb
Raven.configure do |config|
  config.sanitize_fields = Rails.application.config.filter_parameters.map(&:to_s)
end
```

### Rack

Add ```use Raven::Rack``` to your ```config.ru``` or other rackup file (this is automatically inserted in Rails).

### Sinatra

Like any other Rack middleware, add ```use Raven::Rack``` to your Sinatra app.

### Sidekiq, Delayed::Job and Rake

Raven works out-of-the-box with all these tools!

### Authlogic

When using Authlogic for authentication, you can provide user context by binding to session ```after_persisting``` and ```after_destroy``` events in ```user_session.rb```:

```ruby
class UserSession < Authlogic::Session::Base
  # events binding
  after_persisting :raven_set_user_context
  after_destroy :raven_clear_user_context

  def raven_set_user_context
    Raven.user_context( { 'id' => self.user.id, 'email' => self.user.email, 'username' => self.user.username } )
  end

  def raven_clear_user_context
    Raven.user_context({})
  end
end
```

### Disabling Integrations Entirely

If you wish to activate integrations manually (or don't want them activated by default), require "raven/base" instead of "raven" or "sentry-raven".

```ruby
# Gemfile

gem 'sentry-raven', require: false

```

And in your initialization code:

```ruby
require "raven/base"
require "raven/integrations/rails"
require "raven/integrations/delayed_job"
#etc
```

This stops you from calling Raven.inject, which is where all this integration loading occurs.