# BuildClient::AppMeResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **email** | **String** | Email of the user who minted the token |  |
| **app** | [**MeApp**](MeApp.md) |  | [optional] |
| **team** | [**MeTeam**](MeTeam.md) |  | [optional] |

## Example

```ruby
require 'build_client'

instance = BuildClient::AppMeResponse.new(
  email: null,
  app: null,
  team: null
)
```

