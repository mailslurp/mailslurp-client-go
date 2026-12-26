# DevicePreviewScreenshotObservationsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Surface** | Pointer to **string** | Captured surface, for example INBOX_LIST. | [optional] 
**IdentityVerified** | Pointer to **bool** | True when the captured row was matched to the test email before capture. | [optional] 
**IdentityMatchedBy** | Pointer to **string** |  | [optional] 
**CapturedBeforeOpen** | Pointer to **bool** |  | [optional] 
**OtherRowsMasked** | Pointer to **bool** | True when other messages in the list were masked. | [optional] 
**TargetRow** | Pointer to [**DevicePreviewRectDto**](DevicePreviewRectDto) |  | [optional] 
**RowText** | Pointer to **string** | Text read from the email&#39;s row. | [optional] 
**TextSource** | Pointer to **string** | How rowText was read, for example ACCESSIBILITY. | [optional] 
**SubjectVisibleCharacters** | Pointer to **int32** |  | [optional] 
**PreviewVisibleCharacters** | Pointer to **int32** |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


