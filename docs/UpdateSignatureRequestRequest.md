# DocSpring::UpdateSignatureRequestRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | The name of the person the request is for. | [optional] |
| **email** | **String** | Their email address. Null when they have none. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | Your own data about the signature request, such as an ID from your app. | [optional] |
| **auth_type** | [**SignatureRequestAuthType**](SignatureRequestAuthType.md) | How your app authenticated the person before it showed them the signature request. | [optional] |
| **auth_second_factor_type** | [**SignatureRequestAuthSecondFactorType**](SignatureRequestAuthSecondFactorType.md) | The second factor your app authenticated them with, if any. | [optional] |
| **auth_provider** | **String** | The service that authenticated them, such as `google`. Required when `auth_type` is `oauth`. | [optional] |
| **auth_session_started_at** | **Time** | When your app authenticated them. Set for you with `email_link`. | [optional] |
| **auth_session_id_hash** | **String** | A hash of your app's session ID, for the audit trail. | [optional] |
| **auth_user_id_hash** | **String** | Their user ID in your app, or a SHA-256 hash of a salt and the user ID. | [optional] |
| **auth_username_hash** | **String** | Their username in your app, or a SHA-256 hash of a salt and the username. | [optional] |
| **auth_phone_number_hash** | **String** | The phone number they authenticated with, or a SHA-256 hash of a salt and the phone number. | [optional] |
| **access_code** | **String** | A code the person has to enter before the signing page shows them anything: the document, its fields and the questions it asks first. Give it to them yourself, by phone or in person: DocSpring never sends it, keeps only a hash of it and never returns it (`access_code_required` says whether one is set). After 5 wrong codes their links are locked until you email them their link again (`POST /signature_requests/{signature_request_id}/send`) or change their name, email address or access code. A new token doesn't unlock them. Null removes the code. | [optional] |

## Example

```ruby
require 'docspring'

instance = DocSpring::UpdateSignatureRequestRequest.new(
  name: null,
  email: null,
  metadata: null,
  auth_type: null,
  auth_second_factor_type: null,
  auth_provider: null,
  auth_session_started_at: null,
  auth_session_id_hash: null,
  auth_user_id_hash: null,
  auth_username_hash: null,
  auth_phone_number_hash: null,
  access_code: null
)
```

