# BuildClient::UpdateAddonRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **plan** | **String** | New plan as \&quot;service:plan\&quot; or just \&quot;plan\&quot; |  |

## Example

```ruby
require 'build_client'

instance = BuildClient::UpdateAddonRequest.new(
  plan: schematgo:premium
)
```

