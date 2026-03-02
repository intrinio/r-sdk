# ApiResponseSecurityTradingStatus

[//]: # (CLASS:IntrinioSDK::ApiResponseSecurityTradingStatus)

[//]: # (KIND:object)

## Properties

[//]: # (START_DEFINITION)

Name | Type | Description
------------ | ------------- | -------------
**trading_status** | **Character** | The trading status of the security. &nbsp;
**trading_status_reason** | **Character** | The exchange supplied reason for its current status. &nbsp;
**trading_status_updated_on** | [**POSIXlt**](POSIXlt.md) | The time the exchange reported that it changed its trading status. &nbsp;
**security** | [**SecuritySummary**](SecuritySummary.md) | The Security resolved from the given identifier &nbsp;
**market_status** | **Character** | The status of the market. &nbsp;
**messages** | **Character** | A list of messages related to the request, such as warnings or errors. &nbsp;
**messages_data_frame** | Data Frame | Data frame representation of messages

[//]: # (END_DEFINITION)


[//]: # (CONTAINED_CLASS:IntrinioSDK::POSIXlt)


[//]: # (CONTAINED_CLASS:IntrinioSDK::SecuritySummary)


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


