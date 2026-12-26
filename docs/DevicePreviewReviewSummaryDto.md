# DevicePreviewReviewSummaryDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RunId** | **string** |  | 
**Status** | **string** |  | 
**Latest** | Pointer to [**DevicePreviewReviewDecisionDto**](DevicePreviewReviewDecisionDto) |  | [optional] 
**History** | [**[]DevicePreviewReviewDecisionDto**](DevicePreviewReviewDecisionDto) |  | 
**ResolvedIds** | **[]string** | Requests marked resolved by the team | 
**DismissedIds** | **[]string** | Requests dismissed only by the current caller | 
**SlackUpdated** | Pointer to **bool** | False if the review was saved but Slack needs a retry | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


