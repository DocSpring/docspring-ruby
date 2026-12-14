# DocSpring::CancelSubmissionRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **reason** | **String** | A sentence or two for the signers, shown as plain text in the email that tells them the request was cancelled. Links in it are broken up, as in an email message. | [optional] |

## Example

```ruby
require 'docspring'

instance = DocSpring::CancelSubmissionRequest.new(
  reason: null
)
```

