# DevicePreviewNativeTargetAvailabilityDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Target** | **string** |  | 
**BaseTarget** | **string** |  | 
**Provider** | Pointer to **string** |  | [optional] 
**Client** | **string** |  | 
**Surface** | **string** |  | 
**Platform** | **string** |  | 
**FormFactor** | **string** |  | 
**Engine** | **string** |  | 
**Appearance** | **string** |  | 
**Visible** | **bool** |  | 
**CreditCost** | **int64** |  | 
**Tier** | **string** |  | 
**Enabled** | **bool** |  | 
**RequestQueueConfigured** | **bool** |  | 
**Status** | **string** |  | 
**StatusReason** | Pointer to **string** |  | [optional] 
**HealthyWorkers** | **int32** |  | 
**RecentWorkers** | **int32** |  | 
**TimeoutSeconds** | **int64** |  | 
**AvailableSlots** | **int32** |  | 
**PublicPollingWorkers** | **int32** |  | 
**MinimumWorkerReleaseVersion** | Pointer to **string** |  | [optional] 
**DesiredWorkerReleaseVersion** | Pointer to **string** |  | [optional] 
**DesiredReleaseWorkers** | Pointer to **int32** |  | [optional] 
**DesiredReleasePublicPollingWorkers** | Pointer to **int32** |  | [optional] 
**ReleaseVersions** | **map[string]int32** |  | 
**DesiredLanes** | **int32** |  | 
**MatchedLiveLanes** | **int32** |  | 
**IdentityMismatchLanes** | **int32** |  | 
**ServingLanes** | **int32** |  | 
**SpareLanes** | **int32** |  | 
**BusyLanes** | **int32** |  | 
**DegradedLanes** | **int32** |  | 
**QuarantinedLanes** | **int32** |  | 
**ZeroCapacityLanes** | **int32** |  | 
**Incident** | Pointer to [**DevicePreviewTargetIncidentDto**](DevicePreviewTargetIncidentDto) |  | [optional] 
**SupportedCaptures** | Pointer to **[]string** | Captures this target supports, for example message_open and inbox_list. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


