If you want to add context to a custom exception, use the `@__raven_context` member variable.

```ruby
# custom_exception.rb
class CustomException < StandardError
  def initialize(*args)
    @__raven_context = {
      extra: {
        foo: "bar"
      }
    } 
    super(*args)
  end
end
```