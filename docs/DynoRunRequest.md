# BuildClient::DynoRunRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **command** | **String** | Shell command to run (required unless attach is true) | [optional] |
| **type** | **String** | Process type (default: worker) | [optional] |
| **size** | **String** | Dyno size (default: from formation; with attach, like a Heroku one-off dyno) | [optional] |
| **timeout** | **Integer** | Timeout in seconds (30–1800, default: 300) | [optional] |
| **attach** | **Boolean** | Run no Job; return a short-lived ticket to use as the SSH password (bld run) | [optional] |

## Example

```ruby
require 'build_client'

instance = BuildClient::DynoRunRequest.new(
  command: null,
  type: null,
  size: null,
  timeout: null,
  attach: null
)
```

