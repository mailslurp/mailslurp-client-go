# InboxExistsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Exists** | **bool** |  | 
**SoftBounce** | Pointer to **bool** | Inbox is full or simulating a soft bounce via inbox replier or rulesets | [optional] 
**HardBounce** | Pointer to **bool** | Inbox is blocking receiving emails or simulating a hard bounce via inbox replier or rulesets | [optional] 
**SimulationAction** | Pointer to **string** | Selected SMTP bounce simulation action, if any | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


