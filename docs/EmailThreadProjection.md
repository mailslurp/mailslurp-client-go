# EmailThreadProjection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**From** | Pointer to **string** | From sender | [optional] 
**Recipients** | Pointer to [**EmailRecipientsProjection**](EmailRecipientsProjection) |  | [optional] 
**Subject** | Pointer to **string** | Thread topic subject | [optional] 
**CreatedAt** | [**time.Time**](time.Time) | Created at DateTime | 
**UserId** | **string** | User ID | 
**InboxId** | Pointer to **string** | Inbox ID | [optional] 
**To** | **[]string** | To recipients | 
**Cc** | Pointer to **[]string** | CC recipients | [optional] 
**Bcc** | Pointer to **[]string** | BCC recipients | [optional] 
**UpdatedAt** | [**time.Time**](time.Time) | Updated at DateTime | 
**Sender** | Pointer to [**SenderProjection**](SenderProjection) |  | [optional] 
**LastCreatedAt** | Pointer to [**time.Time**](time.Time) | Last email created time | [optional] 
**HasAttachments** | **bool** | Has attachments | 
**Unread** | **bool** | Has unread | 
**LastSender** | Pointer to [**SenderProjection**](SenderProjection) |  | [optional] 
**LastFrom** | Pointer to **string** | Last sender | [optional] 
**MessageCount** | **int32** | Number of messages in the thread | 
**LastBodyExcerpt** | Pointer to **string** | Last body excerpt | [optional] 
**LastTextExcerpt** | Pointer to **string** | Last text excerpt | [optional] 
**Id** | **string** | ID of email thread | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


