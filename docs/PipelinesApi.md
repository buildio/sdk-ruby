# BuildClient::PipelinesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**add_pipeline_app**](PipelinesApi.md#add_pipeline_app) | **POST** /api/v1/pipelines/{pipeline_id_or_name}/apps | add an app to a pipeline |
| [**create_pipeline**](PipelinesApi.md#create_pipeline) | **POST** /api/v1/pipelines | create pipeline |
| [**get_pipeline**](PipelinesApi.md#get_pipeline) | **GET** /api/v1/pipelines/{pipeline_id_or_name} | get a specific pipeline |
| [**get_pipeline_diff**](PipelinesApi.md#get_pipeline_diff) | **GET** /api/v1/pipelines/{pipeline_id_or_name}/diff | compare source app commits to downstream apps |
| [**list_pipeline_apps**](PipelinesApi.md#list_pipeline_apps) | **GET** /api/v1/pipelines/{pipeline_id_or_name}/apps | list apps in a pipeline |
| [**list_pipelines**](PipelinesApi.md#list_pipelines) | **GET** /api/v1/pipelines | list pipelines |


## add_pipeline_app

> <App> add_pipeline_app(pipeline_id_or_name, add_pipeline_app_request)

add an app to a pipeline

Puts an existing app of the same team in the pipeline at the given stage.

### Examples

```ruby
require 'time'
require 'build_client'
# setup authorization
BuildClient.configure do |config|
  # Configure Bearer authorization: bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = BuildClient::PipelinesApi.new
pipeline_id_or_name = 'pipeline_id_or_name_example' # String | Pipeline ID or Name
add_pipeline_app_request = BuildClient::AddPipelineAppRequest.new({app: 'app_example', stage: 'ai'}) # AddPipelineAppRequest | 

begin
  # add an app to a pipeline
  result = api_instance.add_pipeline_app(pipeline_id_or_name, add_pipeline_app_request)
  p result
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->add_pipeline_app: #{e}"
end
```

#### Using the add_pipeline_app_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<App>, Integer, Hash)> add_pipeline_app_with_http_info(pipeline_id_or_name, add_pipeline_app_request)

```ruby
begin
  # add an app to a pipeline
  data, status_code, headers = api_instance.add_pipeline_app_with_http_info(pipeline_id_or_name, add_pipeline_app_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <App>
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->add_pipeline_app_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pipeline_id_or_name** | **String** | Pipeline ID or Name |  |
| **add_pipeline_app_request** | [**AddPipelineAppRequest**](AddPipelineAppRequest.md) |  |  |

### Return type

[**App**](App.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_pipeline

> <Pipeline> create_pipeline(create_pipeline_request)

create pipeline

Creates a pipeline in the given team.

### Examples

```ruby
require 'time'
require 'build_client'
# setup authorization
BuildClient.configure do |config|
  # Configure Bearer authorization: bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = BuildClient::PipelinesApi.new
create_pipeline_request = BuildClient::CreatePipelineRequest.new({name: 'name_example', team: 'team_example'}) # CreatePipelineRequest | 

begin
  # create pipeline
  result = api_instance.create_pipeline(create_pipeline_request)
  p result
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->create_pipeline: #{e}"
end
```

#### Using the create_pipeline_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Pipeline>, Integer, Hash)> create_pipeline_with_http_info(create_pipeline_request)

```ruby
begin
  # create pipeline
  data, status_code, headers = api_instance.create_pipeline_with_http_info(create_pipeline_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Pipeline>
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->create_pipeline_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_pipeline_request** | [**CreatePipelineRequest**](CreatePipelineRequest.md) |  |  |

### Return type

[**Pipeline**](Pipeline.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_pipeline

> <Pipeline> get_pipeline(pipeline_id_or_name)

get a specific pipeline

Retrieves details for a specific pipeline

### Examples

```ruby
require 'time'
require 'build_client'
# setup authorization
BuildClient.configure do |config|
  # Configure Bearer authorization: bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = BuildClient::PipelinesApi.new
pipeline_id_or_name = 'pipeline_id_or_name_example' # String | Pipeline ID or Name

begin
  # get a specific pipeline
  result = api_instance.get_pipeline(pipeline_id_or_name)
  p result
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->get_pipeline: #{e}"
end
```

#### Using the get_pipeline_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Pipeline>, Integer, Hash)> get_pipeline_with_http_info(pipeline_id_or_name)

```ruby
begin
  # get a specific pipeline
  data, status_code, headers = api_instance.get_pipeline_with_http_info(pipeline_id_or_name)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Pipeline>
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->get_pipeline_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pipeline_id_or_name** | **String** | Pipeline ID or Name |  |

### Return type

[**Pipeline**](Pipeline.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_pipeline_diff

> <GetPipelineDiff200Response> get_pipeline_diff(pipeline_id_or_name, source_app)

compare source app commits to downstream apps

Compares the source app current commit to each downstream app via GitHub compare API.

### Examples

```ruby
require 'time'
require 'build_client'
# setup authorization
BuildClient.configure do |config|
  # Configure Bearer authorization: bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = BuildClient::PipelinesApi.new
pipeline_id_or_name = 'pipeline_id_or_name_example' # String | Pipeline ID or Name
source_app = 'source_app_example' # String | Source app ID or name

begin
  # compare source app commits to downstream apps
  result = api_instance.get_pipeline_diff(pipeline_id_or_name, source_app)
  p result
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->get_pipeline_diff: #{e}"
end
```

#### Using the get_pipeline_diff_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetPipelineDiff200Response>, Integer, Hash)> get_pipeline_diff_with_http_info(pipeline_id_or_name, source_app)

```ruby
begin
  # compare source app commits to downstream apps
  data, status_code, headers = api_instance.get_pipeline_diff_with_http_info(pipeline_id_or_name, source_app)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetPipelineDiff200Response>
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->get_pipeline_diff_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pipeline_id_or_name** | **String** | Pipeline ID or Name |  |
| **source_app** | **String** | Source app ID or name |  |

### Return type

[**GetPipelineDiff200Response**](GetPipelineDiff200Response.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_pipeline_apps

> <Array<App>> list_pipeline_apps(pipeline_id_or_name)

list apps in a pipeline

A list of applications in the pipeline.

### Examples

```ruby
require 'time'
require 'build_client'
# setup authorization
BuildClient.configure do |config|
  # Configure Bearer authorization: bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = BuildClient::PipelinesApi.new
pipeline_id_or_name = 'pipeline_id_or_name_example' # String | Pipeline ID or Name

begin
  # list apps in a pipeline
  result = api_instance.list_pipeline_apps(pipeline_id_or_name)
  p result
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->list_pipeline_apps: #{e}"
end
```

#### Using the list_pipeline_apps_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<App>>, Integer, Hash)> list_pipeline_apps_with_http_info(pipeline_id_or_name)

```ruby
begin
  # list apps in a pipeline
  data, status_code, headers = api_instance.list_pipeline_apps_with_http_info(pipeline_id_or_name)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<App>>
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->list_pipeline_apps_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pipeline_id_or_name** | **String** | Pipeline ID or Name |  |

### Return type

[**Array&lt;App&gt;**](App.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_pipelines

> <Array<Pipeline>> list_pipelines(opts)

list pipelines

Lists pipelines for the current user. Defaults to personal team; pass team_id to select a different team.

### Examples

```ruby
require 'time'
require 'build_client'
# setup authorization
BuildClient.configure do |config|
  # Configure Bearer authorization: bearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = BuildClient::PipelinesApi.new
opts = {
  team_id: 'team_id_example' # String | Team ID or name. Defaults to personal team (matching apps#index).
}

begin
  # list pipelines
  result = api_instance.list_pipelines(opts)
  p result
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->list_pipelines: #{e}"
end
```

#### Using the list_pipelines_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<Pipeline>>, Integer, Hash)> list_pipelines_with_http_info(opts)

```ruby
begin
  # list pipelines
  data, status_code, headers = api_instance.list_pipelines_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<Pipeline>>
rescue BuildClient::ApiError => e
  puts "Error when calling PipelinesApi->list_pipelines_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **team_id** | **String** | Team ID or name. Defaults to personal team (matching apps#index). | [optional] |

### Return type

[**Array&lt;Pipeline&gt;**](Pipeline.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

