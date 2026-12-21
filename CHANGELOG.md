# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.8.1, 2026-12-21

- Added the `ReadOnly` field (`*bool`) to `StorageZoneModel`. It reports whether the storage zone is temporarily read-only. While it is read-only, the zone rejects every write and still serves reads.

## v0.8.0, 2026-12-11

- Added the DNS zone resolve endpoint `GET /dnszone/resolve` (`Client.DnsZonePublicResolve` and `ClientWithResponses.DnsZonePublicResolveWithResponse`). It takes a `domain` query parameter and returns the zone ID for an exact domain match. Subdomains do not resolve to their parent zone.
- Added the request builder `NewDnsZonePublicResolveRequest`, the parser `ParseDnsZonePublicResolveResponse`, the response type `DnsZonePublicResolveResponse`, the parameter type `DnsZonePublicResolveParams` and the model `ResolvedDnsZoneModel` with `Domain` and `Id` fields.
- `ClientInterface` and `ClientWithResponsesInterface` gain the new methods. Code that implements or mocks these interfaces must add them.
- Documentation only: the doc comments on the scoped API key methods now say "Team members only see and manage the scoped API keys they created."
- The minimum Go version in `go.mod` is now 1.26.12, which fixes the standard library vulnerabilities GO-2026-7052, GO-2026-7051 and GO-2026-7049 reported by govulncheck.
- The development image `Dockerfile.dev` and the setup reference now use Go 1.26.12.

## v0.7.1, 2026-12-09

- Added the `PullZoneOriginTypeStreamLibrary` constant (value 8) to `PullZoneOriginType`. `PullZoneOriginType.Valid` now returns true for it.
- Added the `FtpEnabled` and `SftpEnabled` fields (`*bool`) to `StorageZoneModel`, `StorageZoneModelAdd` and `StorageZoneSettingsModel`. On `StorageZoneModelAdd`, omitting them defaults to false. On `StorageZoneSettingsModel`, omitting them leaves the current setting unchanged.
- Documentation only: the `OriginType` doc comments on `PullZoneAddModel`, `PullZoneModel` and `PullZoneSettingsModel` now list "8 = Stream Library".

## v0.7.0, 2026-12-04

- Added the scoped API key endpoints: `GET /apikey/scoped` (`Client.ListScopedApiKeysEndpointListScopedApiKeys`), `POST /apikey/scoped` (`Client.CreateScopedApiKeyEndpointCreateScopedApiKey` and `CreateScopedApiKeyEndpointCreateScopedApiKeyWithBody`), `GET /apikey/scoped/permissions` (`Client.GetScopedApiKeyPermissionsEndpointGetScopedApiKeyPermissions`), `GET /apikey/scoped/{id}` (`Client.GetScopedApiKeyEndpointGetScopedApiKey`), `DELETE /apikey/scoped/{id}` (`Client.DeleteScopedApiKeyEndpointDeleteScopedApiKey`) and `POST /apikey/scoped/{id}/copy` (`Client.CopyScopedApiKeyEndpointCopyScopedApiKey` and `CopyScopedApiKeyEndpointCopyScopedApiKeyWithBody`).
- Added the matching `ClientWithResponses` methods with the `WithResponse` suffix, the request builders such as `NewCreateScopedApiKeyEndpointCreateScopedApiKeyRequest`, the `Parse...Response` functions and the `...Response` types for each operation.
- Added the models `CreateScopedApiKeyRequest`, `CreateScopedApiKeyResponse`, `CopyScopedApiKeyRequest`, `GetScopedApiKeyResponse`, `ScopedPermissionInfo`, `ScopedResourceNameResponse`, `ScopedResourceTypeInfo` and `PaginationListModelOfGetScopedApiKeyResponse`, the parameter type `ListScopedApiKeysEndpointListScopedApiKeysParams`, and the aliases `CreateScopedApiKeyEndpointCreateScopedApiKeyJSONRequestBody` and `CopyScopedApiKeyEndpointCopyScopedApiKeyJSONRequestBody`.
- `ClientInterface` and `ClientWithResponsesInterface` gain the new methods. Code that implements or mocks these interfaces must add them.

## v0.6.0, 2026-12-03

- Removed the `PullZoneOriginTypeStreamLibrary` constant (value 8) from `PullZoneOriginType`. `PullZoneOriginType.Valid` now returns false for 8. Code that references the constant must change.
- Added a `JSON429` field and a `GetJSON429` method to `PullZonePublicIndexAllResponse`.
- Documentation only: the `OriginType` doc comments on `PullZoneAddModel`, `PullZoneModel` and `PullZoneSettingsModel` no longer list "8 = Stream Library".
- Documentation only: doc comments on many `ClientInterface` methods and request builders now list the scoped API key permissions they need, for example `Billing.Read`, `DnsZone.Create`, `StorageZone.Statistics` and `AuditLog.Read`.

## v0.5.2, 2026-12-02

- Added the `PullZoneOriginTypeStreamLibrary` constant (value 8) to `PullZoneOriginType`. `PullZoneOriginType.Valid` now returns true for it.
- Documentation only: the `OriginType` doc comments on `PullZoneAddModel`, `PullZoneModel` and `PullZoneSettingsModel` now list "8 = Stream Library".

## v0.5.1, 2026-12-01

- Added Pull Zone tag endpoints: `GET /pullzone/tags` (`Client.ListPullZoneTagsEndpointListTags`), `GET /pullzone/{id}/tags` (`Client.GetPullZoneTagsEndpointGetTags`), `POST /pullzone/{id}/tags` (`Client.AddPullZoneTagsEndpointAddTags` and `AddPullZoneTagsEndpointAddTagsWithBody`) and `DELETE /pullzone/{id}/tags` (`Client.RemovePullZoneTagsEndpointRemoveTags`).
- Added the matching `ClientWithResponses` methods with the `WithResponse` suffix, the request builders `NewListPullZoneTagsEndpointListTagsRequest`, `NewGetPullZoneTagsEndpointGetTagsRequest`, `NewAddPullZoneTagsEndpointAddTagsRequest`, `NewAddPullZoneTagsEndpointAddTagsRequestWithBody` and `NewRemovePullZoneTagsEndpointRemoveTagsRequest`, and the `Parse...Response` functions and `...Response` types for each.
- Added the models `AddPullZoneTagsModel`, `PullZoneTagModel`, `PullZoneTagsModel` and `PaginationListModelOfPullZoneTagsModel`, the parameter types `ListPullZoneTagsEndpointListTagsParams` and `RemovePullZoneTagsEndpointRemoveTagsParams`, and the alias `AddPullZoneTagsEndpointAddTagsJSONRequestBody`.
- `ClientInterface` and `ClientWithResponsesInterface` gain the new methods. Code that implements or mocks these interfaces must add them.
- `DeleteVideoLibraryEndpointDeleteVideoLibraryResponse` now has a `JSON400` field and a `GetJSON400` method that return `*ApiErrorData`.
- Documentation only: the doc comments on `StatisticsPublicGetStatisticsParams.PullZone` and `LoadUserBalanceHistory` now describe scoped API key behavior.

## v0.5.0, 2026-11-17

- `UsageBreakdown.TotalUnits` is now `*float64` instead of `*int64`. Code that reads or assigns this field must change.
- The minimum Go version in `go.mod` is now 1.26.11, which fixes GO-2026-6859 in `net/http` reported by govulncheck.
- The development image `Dockerfile.dev` and the setup reference now use Go 1.26.11.

## v0.4.0, 2026-10-30

- Several model fields now use generated union wrapper types instead of the plain enum types. Code that reads or assigns these fields must change. The wrappers have `As...`, `From...` and `Merge...` methods for the old enum type.
- `DnsRecordModel`: `Type` is now `*DnsRecordModel_Type`, `MonitorType` is `*DnsRecordModel_MonitorType`, `SmartRoutingType` is `*DnsRecordModel_SmartRoutingType` and `AccelerationStatus` is `*DnsRecordModel_AccelerationStatus`. `MonitorStatus` is now `*DnsRecordModel_MonitorStatus`.
- `DnsZoneRecordScanJobResponse.Status` is now `*DnsZoneRecordScanJobResponse_Status`. `DnsZoneRecordScanTriggerResponse.Status` is now `*DnsZoneRecordScanTriggerResponse_Status`.
- `EdgeRuleV2ActionModel.ActionType` is now `*EdgeRuleV2ActionModel_ActionType`. `PriceEstimationModel.PricingType` is now `*PriceEstimationModel_PricingType`.
- `PullZoneModel`: `LogFormat`, `LogForwardingFormat` and `ShieldDDosProtectionType` now use `PullZoneModel_LogFormat`, `PullZoneModel_LogForwardingFormat` and `PullZoneModel_ShieldDDosProtectionType`.
- `PrivateKeyUpdateModel.KeyType` is now `PrivateKeyUpdateModel_KeyType` instead of `PrivateKeyType`. `PrivateKeyUpdateModel` is no longer comparable with `==`.
- The doc comment on `PrivateKeyType` now says `ECDSA` instead of `Ecdsa`.
- Added the union wrapper types listed above, each with `As...`, `From...` and `Merge...` methods.

## v0.3.5, 2026-10-29

- Added `Client.ResetLiveAutoCreateStreamKeyEndpointResetLiveAutoCreateStreamKey` and `ClientWithResponses.ResetLiveAutoCreateStreamKeyEndpointResetLiveAutoCreateStreamKeyWithResponse`. They send `POST /videolibrary/{id}/live/resetAutoCreateStreamKey`.
- Added `Client.ResetVideoLibraryWebhookSigningSecretEndpointResetVideoLibraryWebhookSigningSecret` and `ClientWithResponses.ResetVideoLibraryWebhookSigningSecretEndpointResetVideoLibraryWebhookSigningSecretWithResponse`. They send `POST /videolibrary/{id}/resetWebhookSigningSecret`.
- Added the matching request builders `NewResetLiveAutoCreateStreamKeyEndpointResetLiveAutoCreateStreamKeyRequest` and `NewResetVideoLibraryWebhookSigningSecretEndpointResetVideoLibraryWebhookSigningSecretRequest`, the response parsers, and the `...Response` types for both operations.
- `ClientInterface` and `ClientWithResponsesInterface` gain the four new methods. Code that implements or mocks these interfaces must add them.
- Documentation only: the doc comments on `AllowEarlyPlay`, `Controls`, `EnableDRM` and `ExposeOriginals` in the video library models changed wording.

## v0.3.4, 2026-10-28

- Documentation only. The doc comments on `VideoLibraryModel` and `VideoLibraryUpdateModel` go back to the shorter upstream wording and no longer describe how DRM interacts with early play and original files.
- `VideoLibraryModel.EnableDRM`, `AllowEarlyPlay` and `ExposeOriginals`: the notes that `AllowEarlyPlay` and `ExposeOriginals` are always false while `EnableDRM` is true are removed.
- `VideoLibraryUpdateModel.EnableDRM`, `AllowEarlyPlay` and `ExposeOriginals`: the notes that `EnableDRM` cannot be true together with `AllowEarlyPlay` or `ExposeOriginals` are removed. The note that enabling `AllowEarlyPlay` enables `ExposeOriginals` stays in shorter form.

## v0.3.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.3.2, 2026-10-27

- Documentation only. The doc comments on `VideoLibraryModel` and `VideoLibraryUpdateModel` now describe how DRM interacts with early play and original files.
- `VideoLibraryModel.EnableDRM`, `AllowEarlyPlay` and `ExposeOriginals`: while `EnableDRM` is true, `AllowEarlyPlay` and `ExposeOriginals` are always false.
- `VideoLibraryUpdateModel.EnableDRM` cannot be set to true while `AllowEarlyPlay` or `ExposeOriginals` is true. Setting `AllowEarlyPlay` to true also sets `ExposeOriginals` to true. Original files are not protected by DRM.

## v0.3.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.

## v0.3.0, 2026-10-21

- The Bunny.net spec went back to the `StorageZonePublic` operation ID for `GET /storagezone/regions`. `(*Client).GetStoragezoneRegionsEndpointGetStorageZoneRegions` and `(*ClientWithResponses).GetStoragezoneRegionsEndpointGetStorageZoneRegionsWithResponse` are removed. Use `(*Client).StorageZonePublicGetStorageZoneRegions` and `(*ClientWithResponses).StorageZonePublicGetStorageZoneRegionsWithResponse`.
- The matching request builder, response type and parse function are renamed: `NewGetStoragezoneRegionsEndpointGetStorageZoneRegionsRequest` is now `NewStorageZonePublicGetStorageZoneRegionsRequest`, `GetStoragezoneRegionsEndpointGetStorageZoneRegionsResponse` is now `StorageZonePublicGetStorageZoneRegionsResponse`, and `ParseGetStoragezoneRegionsEndpointGetStorageZoneRegionsResponse` is now `ParseStorageZonePublicGetStorageZoneRegionsResponse`. `ClientInterface` and `ClientWithResponsesInterface` change the same way.
- `StorageRegionModel` no longer has `Id` or `Url`. It now has `Code`, `Continent`, `Endpoint`, `IsMainRegionSupported`, `IsS3Supported`, `Latitude`, `Longitude`, `PricePerGigabyte`, `S3Endpoint` and `Tier`.
- The storage regions response no longer has a 401 case with no content type.
- `DnsZonePublicDeleteResponse` and `DnsZonePublicDeleteRecordResponse` now have `JSON409` and `GetJSON409`.
- Added the `OptimizerHtmlToMarkdownTypePrerendered` constant.
- `VideoLibraryModel` has new fields `LiveStreamCount` and `TotalCount`.
- The development image in `Dockerfile.dev` moves to Go 1.26.10, which fixes GO-2026-6809 in `crypto/x509` reported by `make sec`.

## v0.2.0, 2026-10-19

- `(*Client).StorageZonePublicGetStorageZoneRegions` and `(*ClientWithResponses).StorageZonePublicGetStorageZoneRegionsWithResponse` are gone. Use `(*Client).GetStoragezoneRegionsEndpointGetStorageZoneRegions` and `(*ClientWithResponses).GetStoragezoneRegionsEndpointGetStorageZoneRegionsWithResponse` instead, matching a new operation ID in the Bunny.net spec for `GET /storagezone/regions`.
- The matching request builder, response type and parse function are renamed too: `NewStorageZonePublicGetStorageZoneRegionsRequest` is now `NewGetStoragezoneRegionsEndpointGetStorageZoneRegionsRequest`, `StorageZonePublicGetStorageZoneRegionsResponse` is now `GetStoragezoneRegionsEndpointGetStorageZoneRegionsResponse`, and `ParseStorageZonePublicGetStorageZoneRegionsResponse` is now `ParseGetStoragezoneRegionsEndpointGetStorageZoneRegionsResponse`.
- `StorageRegionModel` no longer has `Code`, `Continent`, `Hostname`, `IsS3Supported`, `Latitude`, `Longitude`, `PricePerGigabyte`, `S3Hostname` or `Tier`. It now has `Id` and `Url` instead. `Name` is unchanged.
- `GetStoragezoneRegionsEndpointGetStorageZoneRegionsResponse` now also recognizes a 401 status with no content type, instead of falling through unhandled.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `bunnynet`, a REST client generated with oapi-codegen from the Bunny.net core API spec version 1.0.0, OpenAPI 3.0.0, at https://core-api-public-docs.b-cdn.net/docs/v3/public.json. All 111 operations across 88 paths are included: CDN pull zones, cache purges, DNS, storage and video library configuration, statistics, load balancers and billing.
- Number fields use `float64` instead of the default `float32`.
- `make generate` downloads the current spec and regenerates the client without spec patches. The spec is not redistributed.
- Added local HTTP contract tests, the compiled README example, development tooling, CI workflows and the `go-bunnynet` agent skill.
