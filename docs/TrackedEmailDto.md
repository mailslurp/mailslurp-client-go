# TrackedEmailDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**BatchId** | **string** |  | 
**Recipient** | **string** |  | 
**ExternalId** | Pointer to **string** |  | [optional] 
**Campaign** | Pointer to **string** |  | [optional] 
**Tags** | **[]string** |  | 
**Metadata** | **map[string]string** |  | 
**InboxId** | Pointer to **string** |  | [optional] 
**TrackOpens** | **bool** |  | 
**TrackClicks** | **bool** |  | 
**State** | **string** | Highest engagement reached by a tracked email | 
**OpenCount** | **int64** |  | 
**HumanOpenCount** | **int64** |  | 
**ClickCount** | **int64** |  | 
**FirstOpenAt** | Pointer to [**time.Time**](time.Time) |  | [optional] 
**FirstHumanOpenAt** | Pointer to [**time.Time**](time.Time) |  | [optional] 
**LastOpenAt** | Pointer to [**time.Time**](time.Time) |  | [optional] 
**FirstClickAt** | Pointer to [**time.Time**](time.Time) |  | [optional] 
**RepliedAt** | Pointer to [**time.Time**](time.Time) |  | [optional] 
**StoppedAt** | Pointer to [**time.Time**](time.Time) |  | [optional] 
**CreatedAt** | [**time.Time**](time.Time) |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


