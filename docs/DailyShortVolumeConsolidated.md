# DailyShortVolumeConsolidated

[//]: # (CLASS:IntrinioSDK::DailyShortVolumeConsolidated)

[//]: # (KIND:object)

## Properties

[//]: # (START_DEFINITION)

Name | Type | Description
------------ | ------------- | -------------
**security_id** | **Character** | The unique identifier of the security. &nbsp;
**symbol** | **Character** | The ticker symbol of the security. &nbsp;
**trade_date** | [**Date**](Date.md) | The date of the reported short volume data in YYYY-MM-DD format. &nbsp;
**total_volume** | **Integer** | The aggregated total volume of shares traded across all FINRA reporting facilities combined. Represents the total off-exchange trading volume for the security on this date. &nbsp;
**short_volume** | **Integer** | The aggregated volume of shares sold short across all FINRA reporting facilities combined. Represents the total off-exchange short selling volume for the security on this date. &nbsp;
**short_exempt_volume** | **Integer** | The aggregated volume of shares sold short with exemptions across all FINRA reporting facilities combined. Includes pre-borrow arrangements, market maker activities, and other regulated short sale exemptions. &nbsp;
**short_volume_ratio** | **Numeric** | The ratio of aggregated short volume to aggregated total volume across all facilities, rounded to 4 decimal places. Ranges from 0.0 to 1.0.  This market-wide metric is useful for: - Comparing short selling intensity between securities - Identifying unusual short volume spikes - Tracking trends in bearish positioning - Assessing relative market sentiment toward a security  &nbsp;
**sources** | **Character** | The list of FINRA reporting facility codes that contributed data to this consolidated aggregate. Multiple facilities typically report on the same security daily, and their volumes are summed here. &nbsp;
**sources_data_frame** | Data Frame | Data frame representation of sources

[//]: # (END_DEFINITION)


[//]: # (CONTAINED_CLASS:IntrinioSDK::Date)


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


