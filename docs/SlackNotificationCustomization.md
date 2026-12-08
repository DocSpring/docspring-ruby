# DocSpring::SlackNotificationCustomization

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **enabled** | **Boolean** | Whether the account Slack notification posts for this template. It also needs to be on itself (`enabled`). |  |
| **customized** | [**Array&lt;SlackNotificationSetting&gt;**](SlackNotificationSetting.md) | The settings this template changes. The others follow the account Slack notification. |  |
| **created_at** | **Time** | When the template first changed the Slack notification. |  |
| **updated_at** | **Time** | When the template's changes last changed. |  |

## Example

```ruby
require 'docspring'

instance = DocSpring::SlackNotificationCustomization.new(
  enabled: null,
  customized: null,
  created_at: null,
  updated_at: null
)
```

