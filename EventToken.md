## Server-to-Server Notification

ref.) [Processing changes for Sign in with Apple accounts - Apple Developer Documentation](https://developer.apple.com/documentation/sign_in_with_apple/processing_changes_for_sign_in_with_apple_accounts)

```ruby
jwt_string = "eyJ..."
event_token = AppleID::EventToken.decode jwt_string
event_token.verify!(client: client)
puts event_token.inspect
```