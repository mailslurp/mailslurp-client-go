# TrackingEventDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EventId** | **string** |  | 
**TrackedEmailId** | **string** |  | 
**Type** | **string** | OPEN or CLICK | 
**LinkIndex** | Pointer to **int32** |  | [optional] 
**LinkUrl** | Pointer to **string** |  | [optional] 
**OccurredAt** | [**time.Time**](time.Time) |  | 
**Classification** | **string** | HUMAN, APPLE_PRIVACY_PREFETCH, SECURITY_SCANNER, PREFETCH or UNKNOWN | 
**Client** | **string** | GMAIL, APPLE_MAIL, OUTLOOK, YAHOO or OTHER | 
**HumanLikely** | **bool** | Opens are signals, not proof: true when the event looks like a person | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


