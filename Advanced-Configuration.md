### SENTRY_DSN

After you complete setting up a project, you'll be given a value which we call a DSN, or Data Source Name. It looks a lot like a standard URL, but it's actually just a representation of the configuration required by Raven (the Sentry client). It consists of a few pieces, including the protocol, public and secret keys, the server address, and the project identifier.

With Raven, you may either set the ```SENTRY_DSN``` environment variable (recommended), or set your DSN manually in a config block:

```ruby
# in Rails, this might be in config/initializers/sentry.rb
Raven.configure do |config|
  config.dsn = 'http://public:secret@example.com/project-id'
end
```

### Environments

As of [v0.10.0](https://github.com/getsentry/raven-ruby/blob/21cb3164e0d0ab91394ba98b78195c4f6342b4bb/changelog.md#0100), events will be sent to Sentry in all environments. If you do not wish
to send events in an environment, we suggest you unset the ```SENTRY_DSN```
variable in that environment.

Alternately, you can configure Raven to run only in certain environments by configuring the `environments` whitelist. For example, to only run Sentry in production:

```ruby
Raven.configure do |config|
  config.environments = %w[ production ]
end
```

Sentry automatically sets the current environment to ```RAILS_ENV```, or if it is not present, ```RACK_ENV```. If you are using Sentry outside of Rack or Rails, you'll need to set the current environment yourself:

```ruby
Raven.configure do |config|
  config.current_environment = 'my_cool_environment'
end
```

### Excluding Exceptions

If you never wish to be notified of certain exceptions, specify 'excluded_exceptions' in your config file.

In the example below, the exceptions Rails uses to generate 404 responses will be suppressed.

```ruby
Raven.configure do |config|
  config.excluded_exceptions = ['ActionController::RoutingError', 'ActiveRecord::RecordNotFound']
end
```

You can find the list of exceptions that are excluded by default in [Raven::Configuration::IGNORE_DEFAULT](https://github.com/getsentry/raven-ruby/blob/5868ef0e45fd300fb560b6f3b8069fd42def421e/lib/raven/configuration.rb#L112). Remember you'll be overriding those defaults by setting this configuration. If you'd just like to add exceptions to the list, do this:

```ruby
Raven.configure do |config|
  config.excluded_exceptions << 'Custom::Exception'
end
```

You can also use a configuration option to determine if an individual event should
be sent to Sentry. Events are passed to the Proc or lambda you provide - returning
`false` will stop the event from sending to Sentry:

```ruby
Raven.configure do |config|
  config.should_capture = Proc.new { |e| true unless e.contains_sensitive_info? }
end
```

### Tags

You can configure default tags to be sent with every event. These can be
overridden in the context or event.

```ruby
Raven.configure do |config|
  config.tags = { environment: Rails.env }
end
```

### SSL Verification

By default SSL certificate verification [is **enabled** in the client](https://github.com/getsentry/raven-ruby/commit/e54be4d78ffdd2af8c7880029f5105ef526245ac). If you'd like
to change this, you can disable verification by passing the ``ssl_verification``
flag:

```ruby
Raven.configure do |config|
  config.ssl_verification = false
end
```

### Asynchronous Delivery

When an error occurs, the notification is immediately sent to Sentry. Raven can be configured
to send notifications asynchronously:

```ruby
Raven.configure do |config|
  config.async = lambda { |event|
    Thread.new { Raven.send_event(event) }
  }
end
```

This example uses a thread, but other tools can be used (GirlFriday, Resque, Sidekiq, SuckerPunch, etc...) as
long as the `event` argument is eventually passed to `Raven.send_event`. Here's an example using [ActiveJob](https://gist.github.com/coorasse/395433b21f787751e3f0861b5bb14409).

### Logging

You can use any logger with Raven - just set config.logger. Raven respects logger
levels.

```ruby
logger = ::Logger.new(STDOUT)
logger.level = ::Logger::WARN

Raven.configure do |config|
  config.logger = logger
end
```

If you are using Rails, Raven will default to using Rails.logger as the logger.

### Encoding

While unlikely that you'll need to change it, by default Raven compresses outgoing messages with gzip. This has a slight impact on performance, but due to the size of many Ruby stacktrace it's required for the serve to accept the content.

To disable gzip, set the encoding to 'json':

```ruby
Raven.configure do |config|
  config.encoding = 'json'
end
```

### Silencing the ready message

Upon start, Raven will write the following message to the log at the INFO level:

    ** [out :: hostname.example.com] I, [2014-07-22T15:32:57.498368 #30897]  INFO -- : ** [Raven] Raven 0.9.4 ready to catch errors"

You can turn off this message:

```ruby
Raven.configure do |config|
   config.silence_ready = true
end
```


## Sanitizing Data (Processors)

If you need to sanitize or pre-process (before its sent to the server) data, you can do so using the Processors
implementation. By default, a single processor is installed (Raven::Processor::SanitizeData), which will attempt to
sanitize keys that match various patterns (e.g. password) and values that resemble credit card numbers.

To specify your own (or to remove the defaults), simply pass them with your configuration:

```ruby
Raven.configure do |config|
  config.processors = [Raven::Processor::SanitizeData]
end
```

You can also specify values to be sanitized. Any strings matched will be replaced with the string mask (********).

One good use for this is to copy Rails' `filter_parameters`:
```ruby
Raven.configure do |config|
  config.sanitize_fields = Rails.application.config.filter_parameters.map(&:to_s) + %w(host User-Agent)
end
```

By default, Sentry sends up a stacktrace with an exception. This stacktrace may contain data which you may consider to be sensitive, including lines of source code, line numbers, module names, and source paths. To wipe the stacktrace from all error reports, require and add the RemoveStacktrace processor:

```ruby
require 'raven/processor/removestacktrace'

Raven.configure do |config|
  config.processors << Raven::Processor::RemoveStacktrace
end
```

## Testing Your Configuration

To ensure you've setup your configuration correctly we recommend running the
included rake task::

```bash
$ rake raven:test[https://public:secret@app.getsentry.com/3825]
Client configuration:
-> server: https://app.getsentry.com
-> project_id: 3825
-> public_key: public
-> secret_key: secret

Sending a test event:
-> event ID: 033c343c852b45c2a3add98e425ea4b4

Done!
```

A couple of things to note:

* This won't test your environment configuration. The test CLI forces your
  configuration to represent itself as if it were running in the production env.
* If you're running within Rails (or anywhere else that will bootstrap the
  rake environment), you should be able to omit the DSN argument.