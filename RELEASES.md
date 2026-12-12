

## 2026-03-30 08:16:22
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.759.3 (2.869.25) https://github.com/speakeasy-api/speakeasy
### Generated
- [go v0.0.14] .
### Releases
- [Go v0.0.14] https://github.com/authlete/authlete-go-sdk/releases/tag/v0.0.14 - .

## 2026-03-30 08:34:37
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.759.3 (2.869.25) https://github.com/speakeasy-api/speakeasy
### Generated
- [go v0.0.15] .
### Releases
- [Go v0.0.15] https://github.com/authlete/authlete-go-sdk/releases/tag/v0.0.15 - .

## 2026-10-19 11:24:43
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.802.0 (2.948.4) https://github.com/speakeasy-api/speakeasy
### Generated
- [go v0.2.1] .
### Releases
- [Go v0.2.1] https://github.com/authlete/authlete-go-sdk/releases/tag/v0.2.1 - .

## 2026-10-19 11:48:38
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.802.0 (2.948.4) https://github.com/speakeasy-api/speakeasy
### Generated
- [go v0.3.1] .
### Releases
- [Go v0.3.1] https://github.com/authlete/authlete-go-sdk/releases/tag/v0.3.1 - .
## v1.0.0
### Added
- Service create and remove (`Service.Create`, `Service.Remove`) add the
  `apiServerId` for you on Authlete SaaS, worked out from the server URL
  (us 76281, jp 53285, eu 63294, br 47363). Nothing to configure.
- `authlete.WithIDPURL` and `authlete.WithAPIServerID` for DC and self-managed
  deployments: IdP operations (service create/remove, audit) go to your own
  IdP, with your cluster ID. The IdP URL must use https (http is allowed only
  on localhost). Set both for a DC deployment, for example
  `WithIDPURL("https://login.example.com")` and `WithAPIServerID(12345)`
  (your Cluster ID); if you use Authlete's IdP from a non-SaaS server URL,
  pass `WithIDPURL("https://login.authlete.com")` with your `WithAPIServerID`.
- `authlete.ErrServiceIDNotSet`: returned before anything is sent when an
  operation needs a service ID and none was set with `WithServiceID` or on
  the request. Previously this sent a malformed request and the server
  returned a 404 or 400.
- `authlete.ErrIDPNotConfigured`: returned before anything is sent when a
  client whose server URL is not an Authlete SaaS cluster calls an IdP
  operation without `WithIDPURL`, so that deployment's token never reaches
  Authlete's shared IdP by default.

Check for both errors with `errors.Is`.

### Behaviour notes
- SaaS clusters are recognised regardless of case, a default port or a
  trailing dot (`https://JP.authlete.com:443` counts as jp), and so is
  `login.authlete.com` when passed to `WithIDPURL`.
- A server URL passed on a single call (`operations.WithServerURL`) is used
  as given: IdP routing does not redirect or block it, but the configured
  `WithAPIServerID` is still added.
- go.mod now declares `go 1.26.10`.

### API changes (OpenAPI spec of 4 Nov 2026)
- Added to `Service`: `HaipVersion`, `NotificationEndpoint`, `NonceEndpoint`,
  `CredentialRequestEncryptionJwks`,
  `CredentialRequestEncryptionEncValuesSupported`,
  `CredentialRequestEncryptionZipValuesSupported`, `Display`,
  `ReturnFullPayload`. Added to `Client`: `HaipVersion`.
- Breaking: `components.ClientLimited` and
  `components.ClientLimitedAuthorization` are removed. The responses that
  used them (`AuthorizationResponse.Client`,
  `ClientAuthorizationGetListResponse.Clients`, `TokenGetListResponse.Client`)
  now use `components.Client`.
- Breaking: `components.ClientClientSource` is renamed `components.ClientSource`
  (constants `ClientSourceDynamicRegistration` and so on).
- Client list and search responses return an error on invalid JSON instead of
  keeping it as an unknown value.


## 2026-12-12 14:08:25
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.814.3 (2.973.1) https://github.com/speakeasy-api/speakeasy
### Generated
- [go v1.0.1] .
### Releases
- [Go v1.0.1] https://github.com/authlete/authlete-go-sdk/releases/tag/v1.0.1 - .