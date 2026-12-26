# EmailTrackingUsageDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PeriodStart** | Pointer to [**time.Time**](time.Time) |  | [optional] 
**PeriodEnd** | Pointer to [**time.Time**](time.Time) |  | [optional] 
**Included** | **int64** |  | 
**Used** | **int64** |  | 
**RemainingIncluded** | **int64** |  | 
**OverageEnabled** | **bool** | Whether tracked emails beyond the allowance are billed rather than refused | 
**OverageThisPeriod** | **int64** |  | 
**Warning** | Pointer to **string** | A warning at 80% and 100% of the allowance, and at 90% of a spend cap | [optional] 
**SpendCap** | Pointer to [**TrackingSpendCapDto**](TrackingSpendCapDto) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


