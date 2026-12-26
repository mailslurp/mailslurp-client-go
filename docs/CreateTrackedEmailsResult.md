# CreateTrackedEmailsResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BatchId** | **string** |  | 
**TrackingHost** | **string** |  | 
**Links** | [**[]TrackedLinkDto**](TrackedLinkDto) |  | 
**UntrackedLinks** | [**[]UntrackedLinkDto**](UntrackedLinkDto) |  | 
**HtmlTemplate** | Pointer to **string** | Template output only: HTML containing {{mailslurp_tracking_token}} | [optional] 
**TextTemplate** | Pointer to **string** |  | [optional] 
**Emails** | [**[]CreatedTrackedEmailDto**](CreatedTrackedEmailDto) |  | 
**Usage** | Pointer to [**EmailTrackingUsageDto**](EmailTrackingUsageDto) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


