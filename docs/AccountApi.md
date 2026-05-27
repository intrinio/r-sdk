# IntrinioSDK::AccountApi

All URIs are relative to *https://api-v2.intrinio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_account_current_usage**](AccountApi.md#get_account_current_usage) | **GET** /account/current_usage | Account Current Usage
[**get_account_websocket_statuses**](AccountApi.md#get_account_websocket_statuses) | **GET** /account/websocket_statuses | Account Websocket Statuses



[//]: # (START_OPERATION)

[//]: # (CLASS:IntrinioSDK::AccountApi)

[//]: # (METHOD:get_account_current_usage)

[//]: # (RETURN_TYPE:IntrinioSDK::ApiResponseAccountUsages)

[//]: # (RETURN_TYPE_KIND:object)

[//]: # (RETURN_TYPE_DOC:ApiResponseAccountUsages.md)

[//]: # (OPERATION:get_account_current_usage_v2)

[//]: # (ENDPOINT:/account/current_usage)

[//]: # (DOCUMENT_LINK:AccountApi.md#get_account_current_usage)

# **get_account_current_usage**

[**View Intrinio API Documentation**](https://docs.intrinio.com/documentation/r/get_account_current_usage_v2)

[//]: # (START_OVERVIEW)

> ApiResponseAccountUsages get_account_current_usage()

#### Account Current Usage


Returns a list of all access codes available with their current usage.

[//]: # (END_OVERVIEW)

### Example

[//]: # (START_CODE_EXAMPLE)
```r
# Setup client
client <- IntrinioSDK::ApiClient$new()

# Configure API key authorization: ApiKeyAuth
client$configuration$apiKey <- "YOUR_API_KEY"

#Configure retries
client$configuration$allowRetries <- TRUE

# Setup API with client
AccountApi <- IntrinioSDK::AccountApi$new(client)
response <- AccountApi$get_account_current_usage()

print(response)
print(response$content)
```

[//]: # (END_CODE_EXAMPLE)

[//]: # (START_DEFINITION)

### Parameters

[//]: # (START_PARAMETERS)

This endpoint does not need any parameter.
<br/>

[//]: # (END_PARAMETERS)

### Return type

[**ApiResponseAccountUsages**](ApiResponseAccountUsages.md)

[//]: # (END_OPERATION)


[//]: # (START_OPERATION)

[//]: # (CLASS:IntrinioSDK::AccountApi)

[//]: # (METHOD:get_account_websocket_statuses)

[//]: # (RETURN_TYPE:IntrinioSDK::ApiResponseWebsocketStatuses)

[//]: # (RETURN_TYPE_KIND:object)

[//]: # (RETURN_TYPE_DOC:ApiResponseWebsocketStatuses.md)

[//]: # (OPERATION:get_account_websocket_statuses_v2)

[//]: # (ENDPOINT:/account/websocket_statuses)

[//]: # (DOCUMENT_LINK:AccountApi.md#get_account_websocket_statuses)

# **get_account_websocket_statuses**

[**View Intrinio API Documentation**](https://docs.intrinio.com/documentation/r/get_account_websocket_statuses_v2)

[//]: # (START_OVERVIEW)

> ApiResponseWebsocketStatuses get_account_websocket_statuses()

#### Account Websocket Statuses


Returns a list of all websocket statuses for the account.

[//]: # (END_OVERVIEW)

### Example

[//]: # (START_CODE_EXAMPLE)
```r
# Setup client
client <- IntrinioSDK::ApiClient$new()

# Configure API key authorization: ApiKeyAuth
client$configuration$apiKey <- "YOUR_API_KEY"

#Configure retries
client$configuration$allowRetries <- TRUE

# Setup API with client
AccountApi <- IntrinioSDK::AccountApi$new(client)
response <- AccountApi$get_account_websocket_statuses()

print(response)
print(response$content)
```

[//]: # (END_CODE_EXAMPLE)

[//]: # (START_DEFINITION)

### Parameters

[//]: # (START_PARAMETERS)

This endpoint does not need any parameter.
<br/>

[//]: # (END_PARAMETERS)

### Return type

[**ApiResponseWebsocketStatuses**](ApiResponseWebsocketStatuses.md)

[//]: # (END_OPERATION)

