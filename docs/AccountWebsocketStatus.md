# AccountWebsocketStatus

[//]: # (CLASS:IntrinioSDK::AccountWebsocketStatus)

[//]: # (KIND:object)

## Properties

[//]: # (START_DEFINITION)

Name | Type | Description
------------ | ------------- | -------------
**feed** | **Character** | The feed name for the connection. &nbsp;
**feed_connection_number** | **Integer** | The connection number for this account within a feed. &nbsp;
**ip** | **Character** | The IP address detected for the client connection. &nbsp;
**connected_on** | [**POSIXlt**](POSIXlt.md) | The UTC time this client connection connected to the server. &nbsp;
**status_updated_on** | [**POSIXlt**](POSIXlt.md) | The UTC time the server updated this client connection status data. &nbsp;
**is_delayed** | [**Logical**](Logical.md) | Whether this connection is delayed an extra 15 minutes from the source. Note that the Delayed SIP source is already delayed, so this value will be FALSE for those connections. &nbsp;
**is_firehose** | [**Logical**](Logical.md) | The client connection is in firehose mode (all channels subscribed). &nbsp;
**trade_subscriptions** | **Integer** | The count of channel subscriptions for trade events. &nbsp;
**quote_subscriptions** | **Integer** | The count of channel subscriptions for ask and bid events. &nbsp;
**refresh_subscriptions** | **Integer** | The count of channel subscriptions for refresh events (OPRA options feed only). &nbsp;
**unusual_activity_subscriptions** | **Integer** | The count of channel subscriptions for unusual activity events (OPRA options feed only). &nbsp;
**packets_per_second** | **Numeric** | The packets per second sent since the last status update. &nbsp;
**total_packets_sent** | **Character** | The total packets sent since the beginning of this connection.  A packet is a group of events sent as one message over the websocket. &nbsp;
**events_per_second** | **Numeric** | The events per second sent since the last status update. &nbsp;
**total_events** | **Character** | The total events sent to this connection&#39;s server-side queue since the beginning of this connection.  An event is an individual occurrence of a trade, quote, etc. &nbsp;
**total_sent_events** | **Character** | The total events sent to the client inside packets. A packet is a group of events sent as one message over the websocket. &nbsp;
**total_drops** | **Character** | The total number of events dropped from the connection&#39;s server-side queue.  Event drops happen when the connection&#39;s server-side queue is full. The server-side queue fills due to client-side connections not receiving packets fast enough, which can be caused by a slow network, or clients not decoupling processing of packets from the receipt of packets. &nbsp;
**queue_depth_percentage** | **Numeric** | The percentage that the connection&#39;s server-side queue is full. 0-100. &nbsp;

[//]: # (END_DEFINITION)


[//]: # (CONTAINED_CLASS:IntrinioSDK::POSIXlt)


[//]: # (CONTAINED_CLASS:IntrinioSDK::POSIXlt)


[//]: # (CONTAINED_CLASS:IntrinioSDK::Logical)


[//]: # (CONTAINED_CLASS:IntrinioSDK::Logical)


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


