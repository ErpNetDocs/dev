# Version 27.1

- [**Excel ranges and formatting in scripts**](../../scripting/files/xlsx.md#read-and-write-ranges) (27.1.2.52)
  Scripts can read or write a range in one call, append rows, and [format Excel reports](../../scripting/files/xlsx.md#format-a-report).

- [**JavaScript execution statistics and limits**](../../domain-api/operations/execute-script.md#result) (27.1.2.50)
  `ExecuteScript` now returns `statementsExecuted`, `allocatedBytes`, and `limits`. Stored JavaScript now has [separate allocation limits](../../scripting/best-practices.md#javascript-memory-limits) of 200 MB for the script and 2 GB in total.

- [**Scripting SDK and ExecuteScript**](../../scripting/apis.md) (27.1.2.49)
  Scripts can [group and aggregate records](../../scripting/domain-model/grouping.md) and [create temporary files](../../scripting/files/temporary-files.md). [Reference filters](../../scripting/domain-model/queries.md#references-nulls-and-custom-properties) now accept only `equals` and `in`. With [`TransactionId`](../../domain-api/operations/execute-script.md#external-transaction-control), only the caller can commit or roll back. Set [`allowExternalEffects=false`](../../domain-api/operations/execute-script.md#external-effects) to suppress emails, webhooks, HTTP requests, and real-time notifications.

- [**Domain API lookups by ID**](../../domain-api/data-manipulation/error-handling.md#record-not-found) (27.1.2.49)
  For missing or inaccessible records, the Domain API now returns `404` instead of `500`.

- [**Selecting custom properties and calculated attributes in the Domain API**](../../domain-api/querying-data/query-options/select.md#select-attribute-groups)
  The `$select` reference now documents two existing keywords. Use `customproperties` to request all custom properties or `calculatedattributes` to request all user-defined calculated attributes. For example, `$select=default,customproperties` adds all custom properties to the default fields.

- [**Basic Authentication is deprecated**](../../auth/configuration/migrating-from-legacy-auth.md#basic-authentication-restrictions)
  Starting with @@name version 27.1, Basic Authentication is deprecated. Support for it will be removed entirely in a future release. The upgrade clears Basic Authentication permissions for all users and trusted applications. Migrate your integrations to OAuth 2.0 before upgrading, or explicitly restore the required permissions if they still depend on Basic Authentication.

- [**API access as an Agent user**](../../auth/flows/token-exchange-use-cases.md#agent-impersonation)
  AI integrations can now act as an active Agent user. The integration's backend uses Token Exchange to obtain an access token for the Agent, and API requests run with that user's permissions. See the [HTTP example](../../auth/samples/token-exchange-agent-example.md).

- [**OAuth 2.0 Token Exchange**](../../auth/flows/token-exchange.md)
  The ID site now supports the Token Exchange grant. Confidential Trusted Applications can exchange a subject token for an ERP.net API access token.

- [**One license per user and device**](../../auth/sessions/license-slot.md)  
  A user working in several windows, tabs or applications on the same device now takes a single license slot. Tokens minted for a user carry the browser they were signed in from as the `erpnet_device_id` claim, and the application server counts licenses per user and device. Sessions without a device, such as Client Credentials service sessions, keep occupying a slot each.

- [**Requests are refused with 503 when no license is available**](../../domain-api/data-manipulation/error-handling.md#no-license-available)  
  The Domain API and the Table API answer a request that cannot get a license with `503 Service Unavailable`, a `Retry-After` header and a JSON body naming the problem, instead of a bare `500`. Any other unhandled error in these sites now returns a readable JSON body as well.

- [**User-defined references**](../../domain-api/common-tasks/custom-property-references.md)  
  Stored attributes can now be configured as references to aggregate-root entities and used as normal Domain API navigation properties, including `$expand` and direct `@odata.id` filtering.

- [**Web Client panel extensions**](../../web-client/registering-extension-panels.md)  
  Register extension panels that are displayed inside entity object forms and receive the current form context.

- [**Document Layout API**](../../web-client/layout-api.md)  
  Inspect and manage Web Client form layouts programmatically, including panels, fields, columns, categories and view modes.

- [**External Identifiers**](../../domain-api/data-sync/external-identifiers.md)  
  Use stable, application-owned identifiers to address ERP.net objects across integrations.

- [**Profile Site Endpoints**](../../building-apps/concepts/profile-site-endpoints.md)  
  Use profile endpoints to retrieve information about the authenticated ERP.net user and related API context.

- [**Faster saves on records with attachments and JSON payloads**](../../domain-api/data-sync/additional-data-json.md)  
  Updates that leave delay-loaded attributes such as `AdditionalDataJson`, `EmbeddedFileContents` and `EmbeddedThumbnailContents` unchanged avoid retrieving their existing payloads, reducing data transfer, memory use and database work.

- [**Domain API logout retains the session (ErpLogin)**](../../domain-api/common-tasks/login-sessions.md#logout-and-session-retention)  
  `POST /api/domain/logout` no longer immediately closes the session or frees its license slot. The session is retained and self-releases after 20 minutes of inactivity, and a later `POST /api/domain/login` with the same credentials reuses it - preventing license multiplexing by cycling logout and login.

- [**Custom entities in the Domain API**](../../domain-api/custom-entities.md)
  Define instance-specific root and sub-entity types, discover them in the live Domain Model, and use their repositories through the Domain API.
