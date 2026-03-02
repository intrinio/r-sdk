# ApiResponseSecurityTradingStatuses

[//]: # (CLASS:IntrinioSDK::ApiResponseSecurityTradingStatuses)

[//]: # (KIND:object)

## Properties

[//]: # (START_DEFINITION)

Name | Type | Description
------------ | ------------- | -------------
**statuses** | [**List of SecurityTradingStatusSummary**](SecurityTradingStatusSummary.md) | The trading statuses of each returned security. &nbsp;
**statuses_data_frame** | Data Frame | Data frame representation of statuses
**market_status** | **Character** | The status of the market. &nbsp;
**messages** | **Character** | A list of messages related to the request, such as warnings or errors. &nbsp;
**messages_data_frame** | Data Frame | Data frame representation of messages
**next_page** | **Character** | The token required to request the next page of the data. If null, no further results are available. &nbsp;

[//]: # (END_DEFINITION)


[//]: # (CONTAINED_CLASS:IntrinioSDK::SecurityTradingStatusSummary)


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


