# DevicePreviewTargetDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**RunId** | **string** |  | 
**CreditCost** | **int64** |  | 
**Provider** | Pointer to **string** |  | [optional] 
**ClientProfile** | Pointer to **string** |  | [optional] 
**DeviceType** | Pointer to **string** |  | [optional] 
**BrowserFamily** | Pointer to **string** |  | [optional] 
**Platform** | Pointer to **string** |  | [optional] 
**ColorScheme** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**FailureCode** | Pointer to **string** |  | [optional] 
**PrimaryScreenshotId** | Pointer to **string** |  | [optional] 
**CreatedAt** | [**time.Time**](time.Time) |  | 
**UpdatedAt** | [**time.Time**](time.Time) |  | 
**Captures** | Pointer to [**[]DevicePreviewTargetCaptureDto**](DevicePreviewTargetCaptureDto) | Extra captures for this target, such as the inbox list. Null when the run did not request any. The target status and primary screenshot always describe the opened email. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


