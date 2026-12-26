# TrackingBatchDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Campaign** | Pointer to **string** |  | [optional] 
**Tags** | **[]string** |  | 
**Metadata** | **map[string]string** |  | 
**Subject** | Pointer to **string** |  | [optional] 
**Output** | **string** | How tracked HTML is returned | 
**TrackOpens** | **bool** |  | 
**TrackClicks** | **bool** |  | 
**TrackingHost** | **string** |  | 
**RecipientCount** | **int32** | Recipients when the batch was created, including any since deleted | 
**Links** | [**[]TrackedLinkDto**](TrackedLinkDto) |  | 
**HtmlTemplate** | Pointer to **string** | Instrumented HTML containing {{mailslurp_tracking_token}}, when HTML was given | [optional] 
**TextTemplate** | Pointer to **string** |  | [optional] 
**Engagement** | [**TrackingSummaryRowDto**](TrackingSummaryRowDto) |  | 
**CreatedAt** | [**time.Time**](time.Time) |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


