# BuildClient::DynoRunTicketResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ticket** | **String** | SSH password, valid for expires_in seconds |  |
| **expires_in** | **Integer** |  |  |
| **size** | **String** |  |  |

## Example

```ruby
require 'build_client'

instance = BuildClient::DynoRunTicketResponse.new(
  ticket: null,
  expires_in: null,
  size: null
)
```

