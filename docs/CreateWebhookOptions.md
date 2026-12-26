# CreateWebhookOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | Public URL on your server that MailSlurp can post WebhookNotification payload to when an email is received or an event is trigger. The payload of the submitted JSON is dependent on the webhook event type. See docs.mailslurp.com/webhooks for event payload documentation. | 
**BasicAuth** | Pointer to [**BasicAuthOptions**](BasicAuthOptions) |  | [optional] 
**Name** | Pointer to **string** | Optional name for the webhook | [optional] 
**EventName** | Pointer to **string** | Optional webhook event name. Default is &#x60;EMAIL_RECEIVED&#x60; and is triggered when an email is received by the inbox associated with the webhook. Payload differ according to the webhook event name. | [optional] 
**IncludeHeaders** | Pointer to [**WebhookHeaders**](WebhookHeaders) |  | [optional] 
**RequestBodyTemplate** | Pointer to **string** | Template for the JSON body of the webhook request that will be sent to your server. Use Moustache style &#x60;{{variableName}}&#x60; templating to use parts of the standard webhook payload for the given event. | [optional] 
**AiTransformId** | Pointer to **string** | AI Transform ID to apply to the webhook event and send a payload matching transform output schema | [optional] 
**UseStaticIpRange** | Pointer to **bool** | Use static IP range when calling webhook endpoint | [optional] [default to false]
**IgnoreInsecureSslCertificates** | Pointer to **bool** | Ignore insecure SSL certificates when sending request. Useful for self-signed certs. | [optional] 
**Tags** | Pointer to **[]string** | Optional list of tags | [optional] 
**EntityId** | Pointer to **string** | Optional ID of the one entity this webhook is for. When set, the webhook is only sent for events about that entity: the run ID for DEVICE_PREVIEW_COMPLETED and DEVICE_PREVIEW_REVIEWED, the inbox placement test run ID for INBOX_PLACEMENT_COMPLETED, and the tracked email ID for TRACKED_EMAIL_OPENED, TRACKED_LINK_CLICKED and TRACKED_EMAIL_REPLIED. Other events do not accept an entityId. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)


