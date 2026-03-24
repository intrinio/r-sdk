# EarningsDateEstimateWithCompany

[//]: # (CLASS:IntrinioSDK::EarningsDateEstimateWithCompany)

[//]: # (KIND:object)

## Properties

[//]: # (START_DEFINITION)

Name | Type | Description
------------ | ------------- | -------------
**company_id** | **Character** | The Intrinio ID for the company &nbsp;
**ticker** | **Character** | The ticker symbol of the company &nbsp;
**fiscal_year** | **Integer** | The fiscal year for the earnings report &nbsp;
**fiscal_period** | **Character** | The fiscal period for the earnings report (Q1, Q2, Q3, Q4, or FY) &nbsp;
**expected_date** | [**Date**](Date.md) | The expected date of the earnings announcement &nbsp;
**expected_8k_at** | [**POSIXlt**](POSIXlt.md) | The expected timestamp when the 8-K filing will be available &nbsp;
**historically_earliest** | **Character** | The earliest date (MM-DD format) this company has historically announced earnings for this fiscal period &nbsp;
**historically_latest** | **Character** | The latest date (MM-DD format) this company has historically announced earnings for this fiscal period &nbsp;

[//]: # (END_DEFINITION)


[//]: # (CONTAINED_CLASS:IntrinioSDK::Date)


[//]: # (CONTAINED_CLASS:IntrinioSDK::POSIXlt)


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


