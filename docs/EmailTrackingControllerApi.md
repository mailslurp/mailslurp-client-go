# MailSlurp\EmailTrackingControllerApi

All URIs are relative to *https://golang.api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateTrackedEmails**](EmailTrackingControllerApi#CreateTrackedEmails) | **Post** /email-tracking/emails | Create tracked emails
[**DeleteTrackedEmail**](EmailTrackingControllerApi#DeleteTrackedEmail) | **Delete** /email-tracking/emails/{id} | Delete a tracked email
[**GetTrackedEmail**](EmailTrackingControllerApi#GetTrackedEmail) | **Get** /email-tracking/emails/{id} | Get a tracked email
[**GetTrackedEmailEvents**](EmailTrackingControllerApi#GetTrackedEmailEvents) | **Get** /email-tracking/emails/{id}/events | List a tracked email&#39;s events
[**GetTrackedEmails**](EmailTrackingControllerApi#GetTrackedEmails) | **Get** /email-tracking/emails | List tracked emails
[**GetTrackingBatch**](EmailTrackingControllerApi#GetTrackingBatch) | **Get** /email-tracking/batches/{batchId} | Get a tracking batch
[**GetTrackingClientReport**](EmailTrackingControllerApi#GetTrackingClientReport) | **Get** /email-tracking/client-report | Get a campaign client report
[**GetTrackingEvents**](EmailTrackingControllerApi#GetTrackingEvents) | **Get** /email-tracking/events | List tracking events for the account
[**GetTrackingRecipients**](EmailTrackingControllerApi#GetTrackingRecipients) | **Get** /email-tracking/recipients | List recipients by engagement
[**GetTrackingSummary**](EmailTrackingControllerApi#GetTrackingSummary) | **Get** /email-tracking/summary | Summarize tracking engagement
[**GetTrackingUsage**](EmailTrackingControllerApi#GetTrackingUsage) | **Get** /email-tracking/usage | Get tracked email usage
[**SetTrackingSpendCap**](EmailTrackingControllerApi#SetTrackingSpendCap) | **Put** /email-tracking/usage/cap | Set the tracking spend cap
[**UpdateTrackedEmail**](EmailTrackingControllerApi#UpdateTrackedEmail) | **Patch** /email-tracking/emails/{id} | Update a tracked email



## CreateTrackedEmails

> CreateTrackedEmailsResult CreateTrackedEmails(ctx, createTrackedEmailsOptions)

Create tracked emails

Instrument email HTML for open and click tracking for each recipient. Returns the HTML to send, or a template and tokens, or tracking URLs only. MailSlurp does not send the email.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**createTrackedEmailsOptions** | [**CreateTrackedEmailsOptions**](CreateTrackedEmailsOptions)|  | 

### Return type

[**CreateTrackedEmailsResult**](CreateTrackedEmailsResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## DeleteTrackedEmail

> DeleteTrackedEmail(ctx, id)

Delete a tracked email

Erase a tracked email and its events. Links in emails already delivered keep redirecting. Usage is not refunded.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()|  | 

### Return type

 (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackedEmail

> TrackedEmailDto GetTrackedEmail(ctx, id)

Get a tracked email

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()|  | 

### Return type

[**TrackedEmailDto**](TrackedEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackedEmailEvents

> []TrackingEventDto GetTrackedEmailEvents(ctx, id, optional)

List a tracked email's events

Opens and clicks for one tracked email, newest first, with how each was classified.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()|  | 
 **optional** | ***GetTrackedEmailEventsOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTrackedEmailEventsOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **optional.Int32**| Maximum events to return, up to 100 | [default to 50]

### Return type

[**[]TrackingEventDto**](TrackingEventDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackedEmails

> PageTrackedEmail GetTrackedEmails(ctx, optional)

List tracked emails

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***GetTrackedEmailsOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTrackedEmailsOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **campaign** | **optional.String**| Optional campaign filter | 
 **tag** | [**optional.Interface of []string**](string)| Optional tag filter; repeat to require every tag | 
 **recipient** | **optional.String**| Optional recipient email filter | 
 **externalId** | **optional.String**| Optional external id filter | 
 **batchId** | [**optional.Interface of string**]()| Optional batch filter | 
 **inboxId** | [**optional.Interface of string**]()| Optional sending inbox filter | 
 **state** | **optional.String**| Optional engagement state filter | 
 **since** | **optional.Time**| Filter by created at after the given timestamp | 
 **before** | **optional.Time**| Filter by created at before the given timestamp | 
 **page** | **optional.Int32**| Optional page index | [default to 0]
 **size** | **optional.Int32**| Optional page size | [default to 20]
 **sort** | **optional.String**| Optional createdAt sort direction ASC or DESC | [default to DESC]

### Return type

[**PageTrackedEmail**](PageTrackedEmail)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackingBatch

> TrackingBatchDto GetTrackingBatch(ctx, batchId)

Get a tracking batch

The links, template and engagement counts of one create call.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**batchId** | [**string**]()|  | 

### Return type

[**TrackingBatchDto**](TrackingBatchDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackingClientReport

> TrackingClientReportDto GetTrackingClientReport(ctx, campaign, optional)

Get a campaign client report

Count image fetch and click device signals on up to 5,000 tracked messages created in a campaign. Counts are per message and can overlap. Defaults to the last 30 days. Image proxy signals leave the device unknown.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**campaign** | **string**|  | 
 **optional** | ***GetTrackingClientReportOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTrackingClientReportOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **since** | **optional.Time**|  | 
 **before** | **optional.Time**|  | 

### Return type

[**TrackingClientReportDto**](TrackingClientReportDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackingEvents

> TrackingEventFeedDto GetTrackingEvents(ctx, optional)

List tracking events for the account

Opens and clicks across all tracked emails in time order. Persist nextCursor and pass it back to read only new events; the polling alternative to webhooks.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***GetTrackingEventsOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTrackingEventsOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **optional.String**| Cursor from the previous call | 
 **since** | **optional.Time**| Where to start without a cursor; default 24 hours ago, at most 30 days | 
 **limit** | **optional.Int32**| Maximum events, up to 200 | [default to 100]
 **type_** | [**optional.Interface of []string**](string)| OPEN or CLICK; repeat for both | 
 **humanOnly** | **optional.Bool**| Only events that look like a person | [default to false]

### Return type

[**TrackingEventFeedDto**](TrackingEventFeedDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackingRecipients

> PageTrackedEmail GetTrackingRecipients(ctx, optional)

List recipients by engagement

Recipients who reached at least `state` and have not reached `notState`. For example state=CLICKED&notState=REPLIED lists people to follow up with.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***GetTrackingRecipientsOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTrackingRecipientsOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **state** | **optional.String**| Minimum stage reached | 
 **notState** | **optional.String**| Stage not yet reached | 
 **campaign** | **optional.String**|  | 
 **tag** | [**optional.Interface of []string**](string)|  | 
 **batchId** | [**optional.Interface of string**]()|  | 
 **since** | **optional.Time**|  | 
 **before** | **optional.Time**|  | 
 **page** | **optional.Int32**|  | [default to 0]
 **size** | **optional.Int32**|  | [default to 20]
 **sort** | **optional.String**|  | [default to DESC]

### Return type

[**PageTrackedEmail**](PageTrackedEmail)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackingSummary

> TrackingSummaryDto GetTrackingSummary(ctx, optional)

Summarize tracking engagement

Tracked, opened, clicked and replied counts and rates, grouped by campaign, tag, batch or day.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***GetTrackingSummaryOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTrackingSummaryOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **groupBy** | **optional.String**|  | [default to CAMPAIGN]
 **campaign** | **optional.String**|  | 
 **tag** | **optional.String**|  | 
 **batchId** | [**optional.Interface of string**]()|  | 
 **since** | **optional.Time**|  | 
 **before** | **optional.Time**|  | 

### Return type

[**TrackingSummaryDto**](TrackingSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTrackingUsage

> EmailTrackingUsageDto GetTrackingUsage(ctx, )

Get tracked email usage

Tracked emails included in this billing period, how many are used and how many remain. Call it before a large batch.

### Required Parameters

This endpoint does not need any parameter.

### Return type

[**EmailTrackingUsageDto**](EmailTrackingUsageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## SetTrackingSpendCap

> EmailTrackingUsageDto SetTrackingSpendCap(ctx, setTrackingSpendCapOptions)

Set the tracking spend cap

Set or clear the account's monthly maximum number of tracked emails, including the allowance. A call that would pass it is refused with W_426_TRACKING_SPEND_CAP_REACHED. Needs an account admin or the MANAGE_BILLING permission.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**setTrackingSpendCapOptions** | [**SetTrackingSpendCapOptions**](SetTrackingSpendCapOptions)|  | 

### Return type

[**EmailTrackingUsageDto**](EmailTrackingUsageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## UpdateTrackedEmail

> TrackedEmailDto UpdateTrackedEmail(ctx, id, updateTrackedEmailOptions)

Update a tracked email

Change tags, metadata or campaign, or stop recording events. Links keep redirecting.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()|  | 
**updateTrackedEmailOptions** | [**UpdateTrackedEmailOptions**](UpdateTrackedEmailOptions)|  | 

### Return type

[**TrackedEmailDto**](TrackedEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)

