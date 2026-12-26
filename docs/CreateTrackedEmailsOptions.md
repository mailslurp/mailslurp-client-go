# CreateTrackedEmailsOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Html** | Pointer to **string** | Email HTML to instrument. Omit to receive tracking URLs only. | [optional] 
**Text** | Pointer to **string** | Optional plain-text part; its URLs are rewritten too | [optional] 
**Subject** | Pointer to **string** |  | [optional] 
**Recipients** | [**[]TrackedEmailRecipientOptions**](TrackedEmailRecipientOptions) |  | 
**Campaign** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to **[]string** |  | [optional] 
**Metadata** | Pointer to **map[string]string** | Metadata returned on every event for every recipient | [optional] 
**TrackOpens** | Pointer to **bool** |  | [optional] [default to true]
**TrackClicks** | Pointer to **bool** |  | [optional] [default to true]
**ExcludeUrlPatterns** | Pointer to **[]string** | Glob patterns of URLs to leave untracked, for example *unsubscribe* | [optional] 
**Output** | Pointer to **string** | How tracked HTML is returned | [optional] [default to OUTPUT_PER_RECIPIENT]
**InboxId** | Pointer to **string** | MailSlurp inbox that sends this email, for reply matching | [optional] 
**MessageId** | Pointer to **string** | RFC Message-ID the sender will use, for reply matching | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


