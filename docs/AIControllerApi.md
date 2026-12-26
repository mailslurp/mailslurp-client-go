# MailSlurp\AIControllerApi

All URIs are relative to *https://golang.api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AssertAIMessage**](AIControllerApi#AssertAIMessage) | **Post** /ai/messages/assert | Check named natural-language assertions against an existing email or SMS
[**CreateTransformer**](AIControllerApi#CreateTransformer) | **Post** /ai/transformer | Create a transformer for reuse in automations
[**CreateTransformerMappings**](AIControllerApi#CreateTransformerMappings) | **Post** /ai/transformer/mappings | Create transformer mapping
[**DeleteAllTransformerMappings**](AIControllerApi#DeleteAllTransformerMappings) | **Delete** /ai/transformer/mappings | Delete all transformer mapping
[**DeleteTransformer**](AIControllerApi#DeleteTransformer) | **Delete** /ai/transformer/{id} | Delete a transformer
[**DeleteTransformerMapping**](AIControllerApi#DeleteTransformerMapping) | **Delete** /ai/transformer/mappings/{id} | Delete transformer mapping
[**DeleteTransformerResult**](AIControllerApi#DeleteTransformerResult) | **Delete** /ai/transformer/results/{id} | Delete a transformer result
[**DeleteTransformerResults**](AIControllerApi#DeleteTransformerResults) | **Delete** /ai/transformer/results | Delete transformer results
[**DeleteTransformers**](AIControllerApi#DeleteTransformers) | **Delete** /ai/transformer | Delete all transformers
[**ExportTransformerResults**](AIControllerApi#ExportTransformerResults) | **Post** /ai/transformer/results/export | Export transformer results
[**ExtractAIMessage**](AIControllerApi#ExtractAIMessage) | **Post** /ai/messages/extract | Extract schema-validated data from an existing email or SMS with verified source evidence
[**GenerateStructuredContentFromAttachment**](AIControllerApi#GenerateStructuredContentFromAttachment) | **Post** /ai/structured-content/attachment | Generate structured content for an attachment
[**GenerateStructuredContentFromEmail**](AIControllerApi#GenerateStructuredContentFromEmail) | **Post** /ai/structured-content/email | Generate structured content for an email
[**GenerateStructuredContentFromSms**](AIControllerApi#GenerateStructuredContentFromSms) | **Post** /ai/structured-content/sms | Generate structured content for a TXT message
[**GetAIMessageModels**](AIControllerApi#GetAIMessageModels) | **Get** /ai/models | List supported message-testing AI models
[**GetExportTransformerResultsJob**](AIControllerApi#GetExportTransformerResultsJob) | **Post** /ai/transformer/results/export/{id} | Get export transformer results job
[**GetTransformer**](AIControllerApi#GetTransformer) | **Get** /ai/transformer/{id} | Get a transformer
[**GetTransformerMapping**](AIControllerApi#GetTransformerMapping) | **Get** /ai/transformer/mappings/{id} | Get transformer mapping
[**GetTransformerMappings**](AIControllerApi#GetTransformerMappings) | **Get** /ai/transformer/mappings | Get transformer mappings
[**GetTransformerResult**](AIControllerApi#GetTransformerResult) | **Get** /ai/transformer/results/{id} | Get transformer result
[**GetTransformerResults**](AIControllerApi#GetTransformerResults) | **Get** /ai/transformer/results | Get transformer results
[**GetTransformerResultsTable**](AIControllerApi#GetTransformerResultsTable) | **Get** /ai/transformer/results/table | Get transformer results table
[**GetTransformers**](AIControllerApi#GetTransformers) | **Get** /ai/transformer | List transformers
[**InvokeTransformer**](AIControllerApi#InvokeTransformer) | **Post** /ai/transformer/invoke | Invoke a transformer
[**TestTransformerMappingMatch**](AIControllerApi#TestTransformerMappingMatch) | **Post** /ai/transformer/mappings/{id}/match | Test transformer mapping match result
[**UpdateTransformer**](AIControllerApi#UpdateTransformer) | **Put** /ai/transformer/{id} | Replace a saved transformer definition
[**ValidateStructuredOutputSchema**](AIControllerApi#ValidateStructuredOutputSchema) | **Post** /ai/structured-content/validate | Validate structured content schema
[**WaitForAIMessage**](AIControllerApi#WaitForAIMessage) | **Post** /ai/messages/wait | Find a message across explicit inboxes or phones, then assert and extract from that same message
[**WaitForAIMessages**](AIControllerApi#WaitForAIMessages) | **Post** /ai/messages/wait-all | Wait for all named email and SMS expectations under one shared deadline and AI token budget



## AssertAIMessage

> AiMessageResult AssertAIMessage(ctx, assertAiMessageOptions, optional)

Check named natural-language assertions against an existing email or SMS

Check named natural-language assertions against an existing email or SMS. Returns PASS, FAIL, INCONCLUSIVE or a distinct operational status. Idempotency-Key enables 15-minute retry deduplication; reuse it only for an identical logical request.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**assertAiMessageOptions** | [**AssertAiMessageOptions**](AssertAiMessageOptions)|  | 
 **optional** | ***AssertAIMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a AssertAIMessageOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**|  | 

### Return type

[**AiMessageResult**](AIMessageResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## CreateTransformer

> AiTransformDto CreateTransformer(ctx, aiTransformCreateOptions)

Create a transformer for reuse in automations

Save an AI transform instructions and schema for use with webhooks and automations

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**aiTransformCreateOptions** | [**AiTransformCreateOptions**](AiTransformCreateOptions)|  | 

### Return type

[**AiTransformDto**](AITransformDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## CreateTransformerMappings

> AiTransformMappingDto CreateTransformerMappings(ctx, createAiTransformerMappingOptions)

Create transformer mapping

Create AI transformer mappings to other entities

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**createAiTransformerMappingOptions** | [**CreateAiTransformerMappingOptions**](CreateAiTransformerMappingOptions)|  | 

### Return type

[**AiTransformMappingDto**](AITransformMappingDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## DeleteAllTransformerMappings

> DeleteAllTransformerMappings(ctx, )

Delete all transformer mapping

Delete all AI transformer mappings

### Required Parameters

This endpoint does not need any parameter.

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


## DeleteTransformer

> DeleteTransformer(ctx, id)

Delete a transformer

Delete an AI transformer and schemas by ID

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


## DeleteTransformerMapping

> DeleteTransformerMapping(ctx, id)

Delete transformer mapping

Delete an AI transformer mapping

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()| ID of transform mapping | 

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


## DeleteTransformerResult

> DeleteTransformerResult(ctx, id)

Delete a transformer result

Delete a saved AI transformer result owned by your account.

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


## DeleteTransformerResults

> DeleteTransformerResults(ctx, optional)

Delete transformer results

Delete your account's saved AI results, optionally for one transformer.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***DeleteTransformerResultsOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a DeleteTransformerResultsOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **aiTransformId** | [**optional.Interface of string**]()|  | 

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


## DeleteTransformers

> DeleteTransformers(ctx, )

Delete all transformers

Delete all AI transformers and schemas

### Required Parameters

This endpoint does not need any parameter.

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


## ExportTransformerResults

> ExportTransformerResponse ExportTransformerResults(ctx, exportTransformerOptions)

Export transformer results

Export AI transformer results in formats such as Excel, CSV, XML etc.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**exportTransformerOptions** | [**ExportTransformerOptions**](ExportTransformerOptions)|  | 

### Return type

[**ExportTransformerResponse**](ExportTransformerResponse)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## ExtractAIMessage

> AiMessageResult ExtractAIMessage(ctx, extractAiMessageOptions, optional)

Extract schema-validated data from an existing email or SMS with verified source evidence

Extract schema-validated data from an existing email or SMS with verified source evidence. Missing or ambiguous data is not invented. Idempotency-Key enables 15-minute retry deduplication; reuse it only for an identical logical request.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**extractAiMessageOptions** | [**ExtractAiMessageOptions**](ExtractAiMessageOptions)|  | 
 **optional** | ***ExtractAIMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a ExtractAIMessageOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**|  | 

### Return type

[**AiMessageResult**](AIMessageResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GenerateStructuredContentFromAttachment

> StructuredContentResultDto GenerateStructuredContentFromAttachment(ctx, generateStructuredContentAttachmentOptions)

Generate structured content for an attachment

Use output schemas to extract data from an attachment using AI

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**generateStructuredContentAttachmentOptions** | [**GenerateStructuredContentAttachmentOptions**](GenerateStructuredContentAttachmentOptions)|  | 

### Return type

[**StructuredContentResultDto**](StructuredContentResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GenerateStructuredContentFromEmail

> StructuredContentResultDto GenerateStructuredContentFromEmail(ctx, generateStructuredContentEmailOptions)

Generate structured content for an email

Use output schemas to extract data from an email using AI

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**generateStructuredContentEmailOptions** | [**GenerateStructuredContentEmailOptions**](GenerateStructuredContentEmailOptions)|  | 

### Return type

[**StructuredContentResultDto**](StructuredContentResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GenerateStructuredContentFromSms

> StructuredContentResultDto GenerateStructuredContentFromSms(ctx, generateStructuredContentSmsOptions)

Generate structured content for a TXT message

Use output schemas to extract data from an SMS using AI

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**generateStructuredContentSmsOptions** | [**GenerateStructuredContentSmsOptions**](GenerateStructuredContentSmsOptions)|  | 

### Return type

[**StructuredContentResultDto**](StructuredContentResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetAIMessageModels

> []AiMessageModelDto GetAIMessageModels(ctx, )

List supported message-testing AI models

Discover enum model selectors, resolved provider models, evaluator versions and token multipliers. Pinned models never silently fall back.

### Required Parameters

This endpoint does not need any parameter.

### Return type

[**[]AiMessageModelDto**](AIMessageModelDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetExportTransformerResultsJob

> ExportTransformerResultJobDto GetExportTransformerResultsJob(ctx, id)

Get export transformer results job

Get the job status for an export

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()|  | 

### Return type

[**ExportTransformerResultJobDto**](ExportTransformerResultJobDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTransformer

> AiTransformDto GetTransformer(ctx, id)

Get a transformer

Get AI transformer and schemas by ID

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()|  | 

### Return type

[**AiTransformDto**](AITransformDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTransformerMapping

> AiTransformMappingDto GetTransformerMapping(ctx, id)

Get transformer mapping

Get an AI transformer mapping

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()| ID of transform mapping | 

### Return type

[**AiTransformMappingDto**](AITransformMappingDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTransformerMappings

> PageAiTransformMappingProjection GetTransformerMappings(ctx, optional)

Get transformer mappings

Get AI transformer mappings to other entities

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***GetTransformerMappingsOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTransformerMappingsOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **aiTransformId** | [**optional.Interface of string**]()|  | 
 **entityId** | [**optional.Interface of string**]()|  | 
 **entityType** | **optional.String**|  | 
 **page** | **optional.Int32**|  | [default to 0]
 **size** | **optional.Int32**| Optional page size. Maximum size is 100. Use page index and sort to page through larger results | [default to 20]
 **sort** | **optional.String**| Optional createdAt sort direction ASC or DESC | [default to ASC]

### Return type

[**PageAiTransformMappingProjection**](PageAITransformMappingProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTransformerResult

> AiTransformResultDto GetTransformerResult(ctx, id)

Get transformer result

Get AI transformer result

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()| ID of transform result | 

### Return type

[**AiTransformResultDto**](AITransformResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTransformerResults

> PageAiTransformResultProjection GetTransformerResults(ctx, optional)

Get transformer results

Get AI transformer results

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***GetTransformerResultsOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTransformerResultsOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **emailId** | [**optional.Interface of string**]()|  | 
 **smsId** | [**optional.Interface of string**]()|  | 
 **attachmentId** | **optional.String**|  | 
 **aiTransformId** | [**optional.Interface of string**]()|  | 
 **aiTransformMappingId** | [**optional.Interface of string**]()|  | 
 **entityId** | [**optional.Interface of string**]()|  | 
 **entityType** | **optional.String**|  | 
 **page** | **optional.Int32**|  | [default to 0]
 **size** | **optional.Int32**| Optional page size. Maximum size is 100. Use page index and sort to page through larger results | [default to 20]
 **sort** | **optional.String**| Optional createdAt sort direction ASC or DESC | [default to ASC]

### Return type

[**PageAiTransformResultProjection**](PageAITransformResultProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTransformerResultsTable

> PageTableData GetTransformerResultsTable(ctx, includeMetaData, flattenArraysToRows, optional)

Get transformer results table

Get AI transformer results in table format

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**includeMetaData** | **bool**|  | 
**flattenArraysToRows** | **bool**|  | 
 **optional** | ***GetTransformerResultsTableOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTransformerResultsTableOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **emailId** | [**optional.Interface of string**]()|  | 
 **smsId** | [**optional.Interface of string**]()|  | 
 **attachmentId** | **optional.String**|  | 
 **aiTransformId** | [**optional.Interface of string**]()|  | 
 **aiTransformMappingId** | [**optional.Interface of string**]()|  | 
 **entityId** | [**optional.Interface of string**]()|  | 
 **entityType** | **optional.String**|  | 
 **page** | **optional.Int32**|  | [default to 0]
 **size** | **optional.Int32**| Optional page size. Maximum size is 100. Use page index and sort to page through larger results | [default to 20]
 **sort** | **optional.String**| Optional createdAt sort direction ASC or DESC | [default to ASC]

### Return type

[**PageTableData**](PageTableData)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## GetTransformers

> PageAiTransformProjection GetTransformers(ctx, optional)

List transformers

List all AI transforms

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***GetTransformersOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a GetTransformersOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **optional.Int32**|  | [default to 0]
 **size** | **optional.Int32**| Optional page size in SMS list pagination. Maximum size is 100. Use page index and sort to page through larger results | [default to 20]
 **sort** | **optional.String**| Optional createdAt sort direction ASC or DESC | [default to ASC]
 **include** | [**optional.Interface of []string**](string)| Optional list of IDs to include in result | 

### Return type

[**PageAiTransformProjection**](PageAITransformProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## InvokeTransformer

> ConditionalStructuredContentResult InvokeTransformer(ctx, invokeTransformerOptions)

Invoke a transformer

Execute an AI transformer to generate structured content

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**invokeTransformerOptions** | [**InvokeTransformerOptions**](InvokeTransformerOptions)|  | 

### Return type

[**ConditionalStructuredContentResult**](ConditionalStructuredContentResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## TestTransformerMappingMatch

> AiTransformMappingMatchResult TestTransformerMappingMatch(ctx, id, optional)

Test transformer mapping match result

Evaluate transform mapping match conditions for given email, sms, or attachment

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()| ID of transform mapping | 
 **optional** | ***TestTransformerMappingMatchOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a TestTransformerMappingMatchOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **emailId** | [**optional.Interface of string**]()|  | 
 **smsId** | [**optional.Interface of string**]()|  | 
 **attachmentId** | **optional.String**|  | 

### Return type

[**AiTransformMappingMatchResult**](AITransformMappingMatchResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## UpdateTransformer

> AiTransformDto UpdateTransformer(ctx, id, aiTransformCreateOptions)

Replace a saved transformer definition

Keep the transformer ID and input mappings. Future runs use the replacement definition. Omitted optional fields are cleared.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | [**string**]()|  | 
**aiTransformCreateOptions** | [**AiTransformCreateOptions**](AiTransformCreateOptions)|  | 

### Return type

[**AiTransformDto**](AITransformDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## ValidateStructuredOutputSchema

> StructuredOutputSchemaValidation ValidateStructuredOutputSchema(ctx, structuredOutputSchema)

Validate structured content schema

Check if a schema is valid and can be used to extract data using AI

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**structuredOutputSchema** | [**StructuredOutputSchema**](StructuredOutputSchema)|  | 

### Return type

[**StructuredOutputSchemaValidation**](StructuredOutputSchemaValidation)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## WaitForAIMessage

> AiMessageResult WaitForAIMessage(ctx, waitForAiMessageOptions, optional)

Find a message across explicit inboxes or phones, then assert and extract from that same message

Find a message across explicit inboxes or phones, then assert and extract from that same message. Checks never select a replacement message after failure. Idempotency-Key enables 15-minute retry deduplication; reuse it only for an identical logical request.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**waitForAiMessageOptions** | [**WaitForAiMessageOptions**](WaitForAiMessageOptions)|  | 
 **optional** | ***WaitForAIMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a WaitForAIMessageOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**|  | 

### Return type

[**AiMessageResult**](AIMessageResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)


## WaitForAIMessages

> AiMessagesResult WaitForAIMessages(ctx, waitForAiMessagesOptions, optional)

Wait for all named email and SMS expectations under one shared deadline and AI token budget

Wait for all named email and SMS expectations under one shared deadline and AI token budget. Idempotency-Key enables 15-minute retry deduplication; reuse it only for an identical logical request.

### Required Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**waitForAiMessagesOptions** | [**WaitForAiMessagesOptions**](WaitForAiMessagesOptions)|  | 
 **optional** | ***WaitForAIMessagesOpts** | optional parameters | nil if no parameters

### Optional Parameters

Optional parameters are passed through a pointer to a WaitForAIMessagesOpts struct


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**|  | 

### Return type

[**AiMessagesResult**](AIMessagesResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints)
[[Back to Model list]](../README#documentation-for-models)
[[Back to README]](../README)

