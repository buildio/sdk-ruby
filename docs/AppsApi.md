# BuildClient::AppsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**connect_app_github**](AppsApi.md#connect_app_github) | **PUT** /api/v1/apps/{app_id}/github | connect an app to a GitHub repository |
| [**enable_app_github_auto_deploy**](AppsApi.md#enable_app_github_auto_deploy) | **PUT** /api/v1/apps/{app_id}/github/auto-deploy | enable automatic deploy from GitHub |


## connect_app_github

> connect_app_github(app_id, connect_app_github_request)

connect an app to a GitHub repository

Connects the app to a repository using the token owner's linked GitHub account.

### Examples

```ruby
require 'time'
require 'build_client'
# setup authorization
BuildClient.configure do |config|
  # Configure Bearer authorization: bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = BuildClient::AppsApi.new
app_id = 'app_id_example' # String | 
connect_app_github_request = BuildClient::ConnectAppGithubRequest.new({repo: 'owner/name'}) # ConnectAppGithubRequest | 

begin
  # connect an app to a GitHub repository
  api_instance.connect_app_github(app_id, connect_app_github_request)
rescue BuildClient::ApiError => e
  puts "Error when calling AppsApi->connect_app_github: #{e}"
end
```

#### Using the connect_app_github_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> connect_app_github_with_http_info(app_id, connect_app_github_request)

```ruby
begin
  # connect an app to a GitHub repository
  data, status_code, headers = api_instance.connect_app_github_with_http_info(app_id, connect_app_github_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue BuildClient::ApiError => e
  puts "Error when calling AppsApi->connect_app_github_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **connect_app_github_request** | [**ConnectAppGithubRequest**](ConnectAppGithubRequest.md) |  |  |

### Return type

nil (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined


## enable_app_github_auto_deploy

> enable_app_github_auto_deploy(app_id, opts)

enable automatic deploy from GitHub

Creates the webhook and deploys on every push to the branch (default: the repo default branch).

### Examples

```ruby
require 'time'
require 'build_client'
# setup authorization
BuildClient.configure do |config|
  # Configure Bearer authorization: bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = BuildClient::AppsApi.new
app_id = 'app_id_example' # String | 
opts = {
  enable_app_github_auto_deploy_request: BuildClient::EnableAppGithubAutoDeployRequest.new # EnableAppGithubAutoDeployRequest | 
}

begin
  # enable automatic deploy from GitHub
  api_instance.enable_app_github_auto_deploy(app_id, opts)
rescue BuildClient::ApiError => e
  puts "Error when calling AppsApi->enable_app_github_auto_deploy: #{e}"
end
```

#### Using the enable_app_github_auto_deploy_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> enable_app_github_auto_deploy_with_http_info(app_id, opts)

```ruby
begin
  # enable automatic deploy from GitHub
  data, status_code, headers = api_instance.enable_app_github_auto_deploy_with_http_info(app_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue BuildClient::ApiError => e
  puts "Error when calling AppsApi->enable_app_github_auto_deploy_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **enable_app_github_auto_deploy_request** | [**EnableAppGithubAutoDeployRequest**](EnableAppGithubAutoDeployRequest.md) |  | [optional] |

### Return type

nil (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

