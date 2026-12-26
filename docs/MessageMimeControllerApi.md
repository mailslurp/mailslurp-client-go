# MailSlurp\MessageMimeControllerApi

All URIs are relative to *https://golang.api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetEmailMime**](MessageMimeControllerApi#GetEmailMime) | **Get** /emails/{emailId}/mime | Inspect MIME parts and recorded envelope for a received email
[**GetEmailMimePart**](MessageMimeControllerApi#GetEmailMimePart) | **Get** /emails/{emailId}/mime/parts/{partIndex} | Download a decoded MIME part of a received email
[**GetEmailOriginal**](MessageMimeControllerApi#GetEmailOriginal) | **Get** /emails/{emailId}/mime/original | Download the original EML bytes of a received email
[**GetSentEmailMime**](MessageMimeControllerApi#GetSentEmailMime) | **Get** /sent/{emailId}/mime | Inspect MIME parts and recorded envelope for a sent or captured submission with a preserved original
[**GetSentEmailMimePart**](MessageMimeControllerApi#GetSentEmailMimePart) | **Get** /sent/{emailId}/mime/parts/{partIndex} | Download a decoded MIME part of a sent or captured submission with a preserved original
[**GetSentEmailOriginal**](MessageMimeControllerApi#GetSentEmailOriginal) | **Get** /sent/{emailId}/mime/original | Download the original EML bytes of a sent or captured submission with a preserved original



## GetEmailMime

> MessageMime GetEmailMime(ctx, emailId)

Inspect MIME parts and recorded envelope for a received email

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**emailId** | [**string**]()|  | 

### Return type

[**MessageMime**](MessageMime)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetEmailMimePart

> string GetEmailMimePart(ctx, emailId, partIndex)

Download a decoded MIME part of a received email

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**emailId** | [**string**]()|  | 
**partIndex** | **int32**|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetEmailOriginal

> string GetEmailOriginal(ctx, emailId)

Download the original EML bytes of a received email

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**emailId** | [**string**]()|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetSentEmailMime

> MessageMime GetSentEmailMime(ctx, emailId)

Inspect MIME parts and recorded envelope for a sent or captured submission with a preserved original

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**emailId** | [**string**]()|  | 

### Return type

[**MessageMime**](MessageMime)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetSentEmailMimePart

> string GetSentEmailMimePart(ctx, emailId, partIndex)

Download a decoded MIME part of a sent or captured submission with a preserved original

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**emailId** | [**string**]()|  | 
**partIndex** | **int32**|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetSentEmailOriginal

> string GetSentEmailOriginal(ctx, emailId)

Download the original EML bytes of a sent or captured submission with a preserved original

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**emailId** | [**string**]()|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)

