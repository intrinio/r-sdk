# OptionRealtime

[//]: # (CLASS:IntrinioSDK::OptionRealtime)

[//]: # (KIND:object)

## Properties

[//]: # (START_DEFINITION)

Name | Type | Description
------------ | ------------- | -------------
**code** | **Character** | The Intrinio Code for the Option. &nbsp;
**ticker** | **Character** | The ticker symbol of the Security for the Option. &nbsp;
**expiration** | [**Date**](Date.md) | The date on which the Option expires. The Option becomes invalid after this date and cannot be exercised. &nbsp;
**expiration_time** | [**POSIXlt**](POSIXlt.md) | The date on which the Option expires. The Option becomes invalid after this date and cannot be exercised. &nbsp;
**strike** | **Numeric** | The strike price is the fixed price at which a derivative can be exercised, and refers to the price of the derivative’s underlying asset.  In a call option, the strike price is the price at which the option holder can purchase the underlying security.  For a put option, the strike price is the price at which the option holder can sell the underlying security. &nbsp;
**type** | **Character** | The type of Option (put or call). &nbsp;

[//]: # (END_DEFINITION)


[//]: # (CONTAINED_CLASS:IntrinioSDK::Date)


[//]: # (CONTAINED_CLASS:IntrinioSDK::POSIXlt)


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


