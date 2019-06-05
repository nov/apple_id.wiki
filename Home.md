# AppleID

"Sign in with Apple" backend library in ruby.

## Install

```
gem install apple_id
```

Require

```ruby
require 'apple_id'
```

## Debugging

Call `AppleID.debug!`, then you'll see all HTTP requests after that line in the log.

In Rails, you'll need to set `AppleID.logger = Rails.logger`.

```ruby
AppleID.debug!
AppleID.logger = Rails.logger
```

## Obtain Access Token & ID Token

See [AppleID::Client](Client).