# TrackingSummaryRowDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | Campaign, tag, batch id or UTC day; null for emails without a campaign | [optional] 
**Tracked** | **int64** |  | 
**AnyOpened** | **int64** | Opened by anything, including Apple privacy preloads and scanners | 
**HumanOpened** | **int64** | Opened in a way that looks like a person | 
**Clicked** | **int64** | Clicked by something other than a security scanner | 
**Replied** | **int64** |  | 
**HumanOpenRate** | **float64** |  | 
**ClickRate** | **float64** |  | 
**ReplyRate** | **float64** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


