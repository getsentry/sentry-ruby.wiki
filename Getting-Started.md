## Requirements

We test on Ruby MRI 1.8.7/REE, 1.9.3, 2.0 and 2.1. JRuby support is experimental - check TravisCI to see if the build is passing or failing.

## Installation

```ruby
gem "sentry-raven", :require => 'raven' #, :github => "getsentry/raven-ruby"
```

## Usage

Set the ``SENTRY_DSN`` environment variable with the value found on your Sentry project settings page. It should resemble something like ```https://public:secret@app.getsentry.com/9999```. It looks a lot like a standard URL, but it's actually just a representation of the configuration required by Raven. It consists of a few pieces, including the protocol, public and secret keys, the server address, and the project identifier.

Setting the ```SENTRY_DSN``` environment variable is the recommended way to configure Raven, but if that isn't an option you can also configure it manually:

```ruby
# in Rails, this might be in config/initializers/sentry.rb
Raven.configure do |config|
  config.dsn = 'http://public:secret@example.com/project-id'
end
```

If you only want to send events to Sentry in certain environments, you should set `config.environments` too:

```ruby
Raven.configure do |config|
  config.dsn = "http://public:secret@example.com/project-id"
  config.environments = ['staging', 'production']
end
```

## Integrations
Most of the time, Raven will automatically capture uncaught exceptions in Rake, Rails, Rack, etc. For a full list of included integrations, and information about how to configure them, see [[Integrations]].