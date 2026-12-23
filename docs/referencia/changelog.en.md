# :material-history: Changelog

DENA documentation version history.

---

## v0.5.41 <small>— 2026-12-18</small> { #v0541 }

!!! success "Current"

**New single login endpoint for administrations, `coldStart` field in Data-Retrieve and `participatingOrgUnits` as a common field.**

Data-Retrieve:

- :material-plus: `semantica/data-retrieve/data/campos-comunes.md` — **`participatingOrgUnits`**: becomes a common field of all objects. Documented its fields (`orgUnit`, `role`), the roles (`RESPONSIBLE`, `MANAGING`, `INFORMER`, `SOLVER`, `OTHER`) and that, when DENA needs a single unit, it takes the first one in the list
- :material-refresh: `campos-comunes.md` — **`originAdmin`**: identifies the administration the data belongs to; one of `id`, `dir3Id` or `oid` is enough. DENA fills in `originAdmin` and `aboutPerson` when they are not provided
- :material-plus: `endpoint-data-retrieve.md` — **`payload.coldStart`**: `true` when the retrieval of that data type is triggered by a coldstart SRMD record and not by an SRMD sent by the administration ([cold start](../arquitectura/configuracion.md))
- :material-refresh: `endpoint-data-retrieve.md` and `index.md` — **Request**: documented all the fields sent by the connector, split into `context` and `payload` (`message.type`, `originAdmin` with value `dena_connector`, `clientInstallment`, `dataOriginInstanceId`, `page`). Documented the `DN00DataRetrieveRequest` class of the `payload`
- :material-refresh: `endpoint-data-retrieve.md` and `index.md` — **Response**: `itemsPagingContext` (`totalItemsCount`, `startPosition`); DENA treats any HTTP code other than `200` as an error and does not read its body; an unregistered person is also answered with `200` and `dataItems: []` (never `404`); note depending on `coldStart`; error example with `SERVER_ERR`; `code` is informative
- :material-refresh: `endpoint-data-retrieve.md` — **Authentication**: mechanisms the connector uses to call the administration (OAuth2, Bearer, Basic, API key)
- :material-refresh: `endpoint-data-retrieve.md` — **Timing**: respond in less than 10 s; DENA waits 10 s per attempt, 30 s in total, and retries up to 3 times on `500`, `502`, `503`, `504`, `408`, `425`, `429` and timeouts
- :material-bug: Removed `originRef` from `service` and `procedure` in the examples (no longer part of the model)
- :material-bug: `index.md`: `denaComponentId` `DENA_ADMIN` → `ADMIN`; HTTP codes table aligned with the endpoint page

Authentication:

- :material-plus: `autenticacion/administracion-core-dena/index.md` — **Single login endpoint**: `POST /admin-client/idb/api/interop/idb/auth/openid-connect/token` (OAuth2 `client_credentials`), the same for all administrations and environments. Used instead of calling Keycloak directly
- :material-refresh: `administracion-core-dena/index.md` — error format (`message`, `code`, `path`, `timestamp`; `1002` missing required field, `1004` invalid `grant_type`), no refresh token is returned, and the full example gets the token before calling Metadata-Sync
- :material-refresh: `seguridad/index.md` (flow 3) and `guia-inicio/ejemplo-end-to-end.md` updated to the new login endpoint

End-to-end example (`guia-inicio/ejemplo-end-to-end.md`):

- :material-bug: Metadata-Sync URL corrected to `/sync/api/admin/interop/sync/metadata`
- :material-bug: Data-Retrieve request and response aligned with the endpoint page (`destinationAdmin`, `ADMINISTRATIVE_RECORD`, `payload`, `data.type`, `recordData`); checklist with a 10 s response time
- :material-plus: Note on the security headers required in calls to DENA

Environments and URLs:

- :material-plus: `guia-inicio/entornos.md` — new page with the base URLs for PRE (Internet and Euskalsarea) and PRO (Euskalsarea only), and an entry in the Getting Started menu
- :material-refresh: `administracion-core-dena/index.md`, `ejemplo-end-to-end.md`, `endpoint-sync-metadata.md` and `matriz-compatibilidad.md` — fixed URLs become `${BASE_URL}`, with a note pointing to "Environments and URLs"

JSON Schema:

- :material-plus: `adjuntos/json-schema.md` — note on the standard version (draft 2020-12)

Versions:

- :material-refresh: Code links for `dena-common-api`, `dena-common-interop-api`, `dena-common-data-api` and `dena-interop-common-data-test` updated to the `PUBLIC-v0.5.41` tag

---

## v0.5.30 <small>— 2026-12-02</small> { #v0530 }

**Full Person semantics (`PERSON_DATA`), new Development assets page and corrected Person Push contract.**

Person semantics (`semantica/data-retrieve/data/persona.md`, ES/EN/EU):

- :material-plus: **Scope of the data (`scope`)**: new section with the four valid values (`WHEN_INDIVIDUAL`, `WHEN_SELF_EMPLOYED`, `WHEN_THIRD_PARTY_EMPLOYED`, `WHEN_PUBLIC_SERVANT`), when each one applies and a warning that the `WHEN_` prefix is mandatory
- :material-plus: **`ContactInfo` structure**: documented the content of `contactData.dataItems[].data`, which had no detail before:
    - email channel (`addr`, `default`, `private`, `usage`, `usageDetails`)
    - phone channel (`number`, `extension`, `type`, `default`, `private`, `usage`, `usageDetails`)
    - postal address (`geoPosition`): free text, geographic breakdown with catalogue `name` and `oid`, staircase, floor and door, multilingual directions
    - coordinates (`position2D`): mapping of `ETRS89`, `GOOGLE` and `ED50` to their EPSG code and how to read `x` and `y`
    - preferred language and `private` flag, at contact and channel level
- :material-plus: **Bank data (`bankAccountData`)**: clarified that `data` is the IBAN itself (r01f type `FinantialIDs.BankAccountID`)
- :material-refresh: **`lastChangedAt`**: explained how DENA-CORE uses it to show the data as NEW, UPDATED or UNCHANGED, and that it must be in UTC
- :material-refresh: **JSON example**: replaced by the real object built by the mock factory `DN99DENATestMockObjFactoryForPersonData`, with email, two phones, preferred language and full address. Added the *How to read the example* section and removed the minimal example

New Development assets page:

- :material-plus: `assets/desarrollo.md` — **Development assets**: basic guide to DENA's public Java libraries, what each one is and what it is used for (ES/EN/EU):
    - `dena-common-api`: base model, message `context` and references
    - `dena-common-interop-api`: common structure of interop messages
    - `dena-common-data-api`: data type catalogue for Data-Retrieve
    - `dena-interop-common-data-test`: mock factories for tests
    - r01f (Fabric): base framework, common types and JSON serialization
- :material-plus: Includes a summary table, the dependency diagram between libraries, how to get them (GitHub and EJIE public Maven repository) and the Maven dependency for each one

Endpoint Person Push to Admin (`semantica/person-sync/endpoints/push/endpoint-person-push-to-admin.md`, ES/EN/EU):

- :material-bug: **Request body**: corrected to the message the administration actually receives (`DN00PersonInteropPushToAdminNotificationMessage`): `context` + `payload` with `syncData` and `person`. Removed the `dataOriginConfigForDataTypeInAdmin` + `notification` format, which is an internal DENA message. Example replaced by a real one from the sandbox
- :material-bug: **`person`**: name and surnames inside `fullName` (`name`, `surname`, `surname2`); clarified that `person` is not sent in `DELETED` and which fields are internal to DENA (`entityVersion`, `numericId`, `personLastUpdateAt`, `trackingInfo`)
- :material-bug: **Events**: only `CREATED`, `UPDATED` and `DELETED`. Removed `ID_CHANGED`: a NIF change arrives as an `UPDATED` with the new `id` and the same `oid`
- :material-bug: **`personHashes`**: now optional (may be absent)
- :material-bug: **Response**: only a `2xx` is success; any other code, including `4xx`, is retried. Removed `404` from the codes table and the `{ error, message }` error body, replaced by the real `PERSON_PUSH_TO_ADMIN_RESP` response. Added the explanation of `401` / `403`
- :material-plus: **New sections**: *When is it sent?* (events, administrations with `person-sync` configured, asynchronous sending), *Headers* (`Authorization`, `X-DENA-*`, `Content-Digest`) and *Retries and timing* (10 s per attempt, up to 3 HTTP attempts, maximum 5 processings)
- :material-refresh: **Authentication**: supported mechanisms (OAuth2, Bearer and Basic). Checklist updated: respond in less than 10 s (previously 30 s) and log the `correlationId`

Versions:

- :material-refresh: Code links for `dena-common-api`, `dena-common-interop-api`, `dena-common-data-api` and `dena-interop-common-data-test` updated to tag `PUBLIC-v0.5.30`
- :material-download: `assets/index.md` — Admin Proxy Person-Sync download link updated to release [`v0.5.30`](https://github.com/DENA-Euskadi/dena-admin-proxy-person-sync-rest/releases/tag/v0.5.30)

---

## v0.5.25 <small>— 2026-11-27</small> { #v0525 }

**New installation and operation guide for the Admin Proxy Person-Sync.**

- :material-plus: `assets/index.md` — **Admin Proxy Person-Sync**: key concepts, quick start, installation (`.jar` / `.war` on Tomcat 11), configuration, `/reload`, common problems and how Push and Pull work (ES/EN/EU)
- :material-download: Download link to release [`v0.5.25`](https://github.com/DENA-Euskadi/dena-admin-proxy-person-sync-rest/releases/tag/v0.5.25) (`denaInteropAdminProxyPersonSyncREST-<version>.jar` / `.war`)

---

## v0.5.20 <small>— 2026-11-13</small> { #v0520 }

**Exhaustive documentation audit against code 0.5.20: ID fixes, real sandbox examples, new models and full semantics review.**

New data types documented:

- :material-plus: `semantica/data-retrieve/data/beneficio-economico.md` — **Economic Benefit** (`ECONOMIC_BENEFIT`): grants, subsidies and financial benefits (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/credencial-persona.md` — **Person Credential** (`PERSON_CREDENTIAL` · `PERSON_CREDENTIAL_FOR_BASQUE_LANGUAGE_DEGREE`): cards, qualifications and language profiles (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/datos-medicos.md` — **Medical Data** (`PERSON_MEDICAL_DATA`): GDPR special category (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/libro-registro.md` — **Administrative Ledger** (`ADMINISTRATIVE_LEDGER`): entry/exit register entries. Replaces deprecated type `registro-oficial` (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/matricula.md` — **Enrollment** (`PERSON_ENROLLMENT` · `PERSON_ACADEMIC_ENROLLMENT`): enrolments and academic enrolments (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/registro-persona.md` — **Person Register** (`ADMINISTRATIVE_PERSON_REGISTER` · `…FOR_HOUSING_PEV` · `…FOR_LAST_WILL` · `…FOR_REVISION_PEV`): PEV registers, last wills and revisions (ES/EN/EU)

Model and API updates (aligned with code 0.5.20):

- :material-bug: `semantica/data-retrieve/`: corrected all `context.dataType.id` DataType IDs in switch/match, tables and examples — from camelCase marshallTypeId (`scheduleItem`) to SCREAMING_SNAKE_CASE enum name (`SCHEDULE`), which is the real value DENA sends. Affected `snippets-codigo` (Java/C#/Python/Node.js/PHP), `guia-implementacion`, `endpoint-data-retrieve`, `operativas/data-retrieve` and `referencia/matriz-compatibilidad`
- :material-bug: `semantica/data-retrieve/data/servicio-administrativo.md` + snippets: corrected `serviceNameByLanguage` → `nameByLanguage` (real `@MarshallField(as="nameByLanguage")` in `DN00AdmistrativeService`)
- :material-bug: `semantica/data-retrieve/guia-implementacion.md`: corrected appointment type field `"type": "IN_PERSON_APPOINTMENT"` → `"typeSchedule"` (real field of `DN00ScheduleItemType` enum)
- :material-bug: `operativas/data-retrieve.md`: corrected Java snippet `UrlCollection.create().addItems(...)` (non-existent method) to correct pattern `new UrlCollection(); urls.add(UrlCollectionItem.createFor(...))`
- :material-bug: `operativas/data-retrieve.md`: corrected message type `PERSON_FETCH_DATA` → `CLIENT_RETRIEVE_REQ/RESP`
- :material-bug: `operativas/metadata-sync.md` + `semantica/metadata-sync/`: corrected `ADMIN_NOTICE` → `ADMINISTRATIVE_NOTICE`; `RECORDS` → `ADMINISTRATIVE_RECORD` across multiple files
- :material-bug: `guia-inicio/ejemplo-end-to-end.md`: corrected `"url"`/`"language"` → `"value"`/`"lang"` in URLs, `"fromDataOrigin"` → `"fromDataOriginInstance"`, `RECORDS` → `ADMINISTRATIVE_RECORD`
- :material-plus: `semantica/semantica-base/http-headers.md` + `autenticacion/administracion-core-dena/`: documented header **`X-DENA-ORG-ADMIN-ID`** as **required** in all administration requests to DENA — must contain the administration's NIF/VAT (same value as `context.originAdmin.id`); added to mandatory headers table, dedicated explanatory section and updated bash script
- :material-bug: `autenticacion/administracion-core-dena/index.md`: corrected digest algorithm — `X-DENA-Data-Digest` = SHA-256(**timestamp + correlationId + body**), not body only; Base64 encoding (not hex); format `SHA-256=:{base64}:`
- :material-refresh: `semantica/semantica-base/modelo/data-type-ref.md`: rewritten for external administrations — shows SCREAMING_SNAKE_CASE external IDs with link to each type's documentation
- :material-refresh: `semantica/semantica-base/modelo/message-types.md`: completed with all 26 `DN00InteropMessageType` enum types (`_REQ`/`_RESP` pairs, origin→destination); added missing components
- :material-refresh: `semantica/metadata-sync/endpoint-sync-metadata.md`: URL corrected to `https://api-batera.pre.dena.eus/sync/api/admin/interop/sync/metadata`; request/response examples replaced with real sandbox data
- :material-plus: Real sandbox log examples integrated across `data-retrieve`, `metadata-sync` and `person-sync`
- :material-bug: All Mermaid `click` URLs corrected for MkDocs URL-relative resolution (trailing slash)
- :material-bug: Help & Reference section reviewed: DataType IDs, field names and version examples corrected
- :material-translate: All changes reflected in ES, EN and EU

---

## v0.5.4 <small>— 2026-10-20</small> { #v054 }

**Highlighting of common (inherited) fields in the Data-Retrieve data-type pages.**

Updates:

- :material-refresh: All root Data-Retrieve data-type pages (appointment, record, notification, official-registry, payment, person) now mark the **common** fields inherited from `DN00DENADataExchangedObjectBase` (`oid`, `id`, `lastChangedAt`, `urls`) with a DENA-green <span class="field-badge--common">common</span> badge in the attributes table
- :material-plus: Each page's JSON examples highlight (in DENA green) the common-field lines and add an explanatory legend below the code block, with a reference to [campos-comunes.md](../semantica/data-retrieve/data/campos-comunes.md)
- :material-bug: Added the mandatory `lastChangedAt` field (previously missing) to the attributes table and to every JSON example of each type; it is the field DENA-CORE uses to compute the NEW/UPDATED/UNCHANGED state in the UI
- :material-refresh: Completed the "inherited fields" reference of each page to include `lastChangedAt`
- :material-translate: All changes reflected in ES, EN and EU

---

## v0.5.3 <small>— 2026-10-19</small> { #v053 }

**Publication of the services' Swagger/OpenAPI and update of the REST messages JSON Schema.**

New content:

- :material-plus: `operativas/metadata-sync.md`: new "Interactive API (Swagger)" section linking to the Swagger UI of the **admin-sync-rest** service in PRE ([`/sync/swagger-ui`](https://api-batera.pre.dena.eus/sync/swagger-ui/index.html)) and to its OpenAPI specification (`/sync/v3/api-docs`)
- :material-plus: `operativas/person-sync.md`: new "Interactive API (Swagger)" section linking to the Swagger UI of **person-admin-sync-rest** ([`/person-sync/swagger-ui`](https://api-batera.pre.dena.eus/person-sync/swagger-ui/index.html)) and **person-admin-rest** ([`/person/swagger-ui`](https://api-batera.pre.dena.eus/person/swagger-ui/index.html)) in PRE

- :material-plus: New **Tools → Swagger Resources** page (`adjuntos/swagger.md`) centralising the links to the Swagger UIs (PRE) and the OpenAPI JSON specifications of the three services
- :material-plus: New **Person Query** endpoint pages (`semantica/person-sync/endpoints/query/`): Fetch (`/person/api/admin/persons/{oid}` and `/byId/{id}`), Head (`.../{oid}:head` and `.../byId/{id}:head`) and Search (`/person/api/admin/persons`), with the real request/response of the `person-admin-rest` service; this is the *on-line* Pull mode (real-time REST query). Linked from `person-sync/index.md` and the nav

Updates:

- :material-refresh: Operations (Data-Retrieve, Metadata-Sync, Person-Sync): homogeneous **Available resources** section linking Swagger UI (where applicable), JSON Schema and Postman Resources; Data-Retrieve clarifies the endpoint is implemented by the administration (no DENA Swagger)
- :material-refresh: `adjuntos/json-schema.md`: the JSON Schema is now referenced by the PRE URL (`/jsonschema-utils/json-schema`, with `download=true`/`false`) instead of a local file; removed the `docs/adjuntos/json-schema/dena-rest-messages.schema.json` file
- :material-refresh: `referencia/faq.md`: the Swagger/OpenAPI question now links directly to the published Swagger UIs of each service instead of stating they were "in the process of being published"
- :material-translate: All changes reflected in ES, EN and EU; reference environment **PRE**

---

## v0.5.2 <small>— 2026-09-29</small> { #v052 }

**Documentation synchronised with code revision 0.4.16 of the DENA common API.**

New content:

- :material-plus: `arquitectura/arquitectura-servicios.md`: documented the client REST proxy base (`DN00ClientAPIRESTServiceProxyBase`) and the CORE proxy marker interface (`DN00IsDENACOREServiceProxy`), with their behaviour (JSON marshalling, configurable retries)
- :material-plus: New security context user model page (`seguridad/modelo-usuarios.md`): documented the new administration system user (`DN00DENAAdminSystemUser`) alongside the person and management users

Fixes against code 0.4.16:

- :material-refresh: Refs model (object-ref, person-ref, org-admin-ref, data-type-ref): actual fields `oid`/`id`/`dir3Id`; removed non-existent fields (`objectOid`, `createTS`, `lastUpdateTS`, `deleteTS`, `url`, `personId`, `orgId`, `officialId`)
- :material-refresh: Interop message model: actual structure `context` + `protocol` + `payload`; `context.message.{type,correlationId,interopRouteData}`; derived `flowDirection`; simplification (removed `__DN00IsInteropMessagePayload`)
- :material-refresh: Data-retrieve data model: `originAdmin`/`aboutPerson` (previously `*Ref`), added `lastChangedAt`
- :material-refresh: Base semantics: `status` (code/errorId/details), `consentOid`, `sync-types` (`DN00SyncMetaDataFromAdminToCOREItem`), http-headers and language-texts aligned with the code
- :material-refresh: Code links and JSON examples (ES/EN/EU) updated to the actual model
- :material-refresh: `semantica/data-retrieve/data/pago.md`: added "Format schema (`schema`)" section with the 14 supported formats and a notice that DC validation is not implemented
- :material-refresh: `semantica/data-retrieve/data/persona.md`: fixed the example `entity` to `CAIXESBB` (valid BIC)
- :material-refresh: `semantica/data-retrieve/data/notificacion.md`: clarified the `type` field (enum `OFFICIAL_NOTICE`/`COMMUNICATION`, `DN00AdministrativeNoticeType`) versus the polymorphic discriminator `administrativeNotice`
- :material-refresh: `semantica/semantica-base/modelo/data-type-ref.md`: rewrote the `dataType` explanation for administrations — separated the three pieces (`id`=`DN00DataTypeID`, `oid`=`DN00DataTypeOID`, container `DN00DataTypeRef`) from the `DN00DataTypeEnum` catalog, making clear that reading `dataType.id` is enough
- :material-refresh: Fixed JSON examples where the `dataType` `oid` repeated the `id` value (now a sample GUID), avoiding confusion

Content fixes (examples verified field by field against the 0.4.16 code):

- :material-bug: `pago.md`: direct debit frequency enum values fixed to the real ones (`DAILY`/`WEEKLY`/`MONTHLY`/`QUARTERLY`/`YEARLY`, `r01f.types.datetime.TimeFrequency`); removed non-existent values (`BIWEEKLY`/`BIMONTHLY`/`BIANNUAL`/`ANNUAL`)
- :material-bug: `person-sync` (person-hashes, endpoint-person-push-to-admin): field `allNamesHash` → `fullNameHash` (`DN00PersonHashes`)
- :material-bug: `metadata-sync` (endpoint-sync-metadata): message type `ADMIN_SYNC_METADATA` → `ADMIN_SRMD_SYNC_REQ`/`ADMIN_SRMD_SYNC_RESP` (`DN00InteropMessageType`)
- :material-bug: Field `fromDataOrigin` → `fromDataOriginInstance` in SRMD examples (`DN00SyncMetaDataFromAdminToCOREItem`): metadata-sync, end-to-end example, architecture, code examples, authentication
- :material-bug: `denaComponentId` with non-existent values (`apiGateway`, `DENA_POSTMAN`, `DENA_INTEROP_ADMIN_SYNC`) fixed to real values of the `DN00InteropComponent` enum (`CLIENT_INSTALLMENT`/`DENA_CORE`/`DENA_ADMIN_CONNECTOR`/`ADMIN`) in data-retrieve, metadata-sync and person-sync endpoints
- :material-bug: `endpoint-person-push-to-admin.md`: rewrote the push model to the real structure (`DN00PersonSyncPushToAdminFromCOREToConnectorInternalSide` → `notification` with `syncData` and `person`); removed the interop envelope and the `PERSON_PUSH_TO_ADMIN` type (non-existent in 0.4.16); response described by HTTP code as per `DN01PersonPushToAdminJobProcessor`
- :material-plus: Each data type page (record, notification, official register, payment, appointment, person) now shows its Type ID (DataTypeID) in the header, with the `DN00DataTypeEnum` value

Verification:

- :material-check-all: Verified the 92 source-code links (`{% raw %}{{ repos.*_blob }}{% endraw %}`) against the `PUBLIC-v0.4.16` tag of the public mirrors: all resolve correctly
- :material-check-all: Cross-checked field by field the JSON/Java examples and tables of all semantics, endpoints, metadata-sync and person-sync pages against the real 0.4.16 classes
- :material-bug: `endpoint-sync-metadata.md` (SRMD): the request `payload` is a direct **array** of items (`Collection<DN00SyncMetaDataFromAdminToCOREItem>`); removed the `payload.items` wrapper. Response: `code`/`errorId`/`details` at root level and `payload` = `DN00SyncMetaDataFromAdminCOREProcessingInfo` directly (transactionOid/receivedItemsCount/processedOK/processedNOK), without the `processingInfo` wrapper
- :material-bug: Code examples aligned to the real RETRIEVE format (snippets-codigo in 5 languages, guia-implementacion, ejemplos-codigo, ejemplo-end-to-end, operativas/data-retrieve, troubleshooting, errores-troubleshooting): request with `context` (`subjectPerson`/`dataType`/`destinationAdmin`) and response with `dataItems[].data`
- :material-bug: `endpoint-data-retrieve.md` (RETRIEVE): rewrote the request to the real format the connector sends to the administration — `context` with `subjectPerson`, `dataType` and `destinationAdmin` (verified against `DN01ConnectorRequestSerializer` and the demo1 connector, `local/develop`) — instead of the full interop envelope. Clarified that DENA does **not** impose the route: it posts to the URL the administration configures (the base connector exposes it at `/api/connector/retrieveData` as a reference). Also fixed the response (`DN00DataRetrieveResponseFromAdmin`): each `dataItems` element wraps the object in a `data` field, with `proposedScheduleItems` and `itemsPagingContext`

Translations:

- :material-translate: Translated to EN and EU the pages that only existed in ES (arquitectura-servicios, configuracion, tipos-dato-base, data-retrieve/index)

HTTP headers and calls review (verified against the traffic-flow and the demo1 connector on `local/develop`):

- :material-bug: `http-headers`: fixed the digest description against `DN01HashService`/`DN00InteropHeaders` — `Content-Digest` = SHA-256 of the **body only**; `X-DENA-Data-Digest` = SHA-256 of `X-DENA-This-TimeStamp + X-DENA-Message-Correlation-Id + body`; real value format `SHA-256=:<base64>:`; timestamps in milliseconds
- :material-minus: `http-headers`: removed the `If-Modified-Since` header (documented but nonexistent in the code)
- :material-plus: `http-headers`: added a note on mandatory traffic-flow headers (HTTP 400 if missing; HTTP 401 if the digest does not match)
- :material-refresh: Person-Sync: added the pre-generated Pull endpoint pages (by type and hour, and by OID); rewrote the Push endpoint (no fixed route: DENA posts to the configured URL) with per-event processing guidance (`CREATED`/`UPDATED`/`ID_CHANGED`/`DELETED`, including the recommendation to delete the associated data on `DELETED`) and HTTP-status-based response; fixed the bespoke download route (`.../bespokes/{jobOid}/asset`)
- :material-bug: Endpoint routes aligned: the endpoints implemented by the administration (Data-Retrieve, Person Push) use the URL the admin configures (routes shown as examples); metadata-sync = `/api/admin/interop/sync/metadata`; removed nonexistent routes (`/api/person-push`, `/syncMetadata`, `/persons/export`) in faq, matriz-compatibilidad and metadata-sync diagrams
- :material-check-all: Verified field by field against the code the 8 data-retrieve data types and their state enums (record/notice/register/payment/directDebit, contactType, schedulePriority) and the SRMD model (`DN00SyncMetaDataFromAdminToCOREItem`, `DN00SyncMetaDataFromAdminCOREProcessingInfo`): aligned

New content (documents and reference architectures):

- :material-plus: New **Tools → Documents (PDF)** section (`adjuntos/documentos.md`) with the downloadable reference PDFs (DENA-Architecture, DENA-CORE Services for Admins, DENA-CORE Services for Client App)
- :material-plus: New **Architecture → Reference Architectures** page (`arquitectura/arquitecturas-referencia.md`), faithful to the integration section of the admins PDF (Person Sync, SRMD sending with Apache NiFi + Kafka, and data-retrieve with DB views), with the official diagram extracted from the document

Content improvements from the PDF (verified against the 0.4.16 code):

- :material-plus: `metadata-sync/index.md`: added the "How to detect changes in your administration" section (what+when pattern, sample DB table and SQL with `COALESCE(LAST_UPDATED_AT, CREATED_AT)`)
- :material-plus: `data-retrieve/data/campos-comunes.md`: reinforced the importance of `lastChangedAt` (why it is critical for the new/updated state in the DENA-APP UI)
- :material-plus: `data-retrieve/guia-implementacion.md`: added a note about DENA's custom *HttpMessageConverter* for marshalling model objects in Spring (`ModelObjectConverterBase` in `DN01CoreBootstrapRESTBootstrapConfigBase`), which the PDF left as a TODO

Cleanup and typos:

- :material-minus: Removed the temporary page `arquitectura-dena-completa.md` (ES/EN/EU) and its references in the nav and the Person-Sync index: its content is already consolidated into `arquitectura/index.md`
- :material-bug: Fixed «ficheo» → «fichero» typos (operativas/person-sync, arquitectura/index, arquitectura-servicios)

---

## v0.5.1 <small>— 2026-09-08</small> { #v051 }

**Complete Person-Sync documentation extracted from DENA-Architecture.docx and DENA-CORE-Services_for_admins.docx.**

New architecture content:

- :material-plus: "Person-Sync" section expanded with Push, Pull On-line and Pull Off-line
- :material-plus: Mermaid flow diagrams for Bespoke job flow
- :material-plus: JSON payload examples (Push, Pull On-line, Bespoke requests)
- :material-plus: Documented job states: REGISTERED, BEING_PROCESSED, FINISHED_OK, FINISHED_NOK
- :material-plus: Java API examples for arquitectura-servicios.md
- :material-plus: Images extracted from Word: image18.png (Person-Sync Overview), image7.png (DENA Push)

Translations:

- :material-translate: arquitectura/index.md: full content translated to EN and EU
- :material-translate: arquitectura/arquitectura-servicios.md: Java examples translated

Cleanup:

- :material-minus: Removed image8.png from Admin Pull (did not match the context)
- :material-minus: Temporary file arquitectura-dena-completa.md consolidated into arquitectura/index.md

---

## v0.5.0 <small>— 2026-08-24</small> { #v050 }

**Comprehensive documentation improvement: structure, content, consistency and translations.**

Inconsistencies fixed:

- :material-bug: "More information" section tripled in arquitectura/index.md
- :material-bug: `REGISTRY` corrected to `REGISTER` (canonical enum value) in 6 files
- :material-bug: Incorrect colour legend in semantica/index (violet → yellow)
- :material-bug: Obsolete date in sistema-versionado.md
- :material-bug: TRANSLATION_TRACKER with contradictory counters

New content:

- :material-plus: Complete End-to-End example (token + SRMD + Data-Retrieve + bash script)
- :material-plus: API limits and restrictions page (documented timeouts)
- :material-plus: Java Spring Boot code examples (controller, entity, metadata-sync service, token service)
- :material-plus: Glossary expanded with 6 terms: Cold-Start, Connector, Data Origin Instance, DENA-APP, DENA-CORE, SRMD

Security and authentication restructuring:

- :material-refresh: "Your System Calls DENA" integrates get-token + security headers (field generation)
- :material-refresh: "DENA Calls Your System" integrates JWT model + services + alternative mechanisms (OAuth, mTLS, CAS, API Key, Basic Auth, WS-Security)
- :material-minus: Removed modelo.md, servicios.md and endpoint-get-token.md (integrated into main pages)

Improvements to existing content:

- :material-refresh: Data-Retrieve: example JSON with complete interop structure (collapsible)
- :material-refresh: Data-Retrieve: "Reference code" section with links to tests and DN00InteropHeaders
- :material-refresh: Metadata-Sync: clarification of "what changed and when" (not who)
- :material-refresh: Metadata-Sync: documentation of fromDataOrigin, IDs vs OIDs, classic data origin error
- :material-refresh: ES/EN/EU index unified with identical narrative structure

Inclusive language:

- :material-refresh: Full filtering: "user" → "person", "citizen" → "citizen person/citizenship"
- :material-refresh: Applied in ES, EN and EU (citizen → person, herritarra → pertsona)

Cleanup:

- :material-minus: Empty ADRs removed (0001, 0002)
- :material-minus: Unpublished legacy files removed (vision-general-detallada, seguridad, servicios-core-admins)
- :material-minus: Obsolete translations removed and regenerated

Translations:

- :material-translate: New or updated EN+EU translations for all modified pages
- :material-translate: operativas/data-retrieve, metadata-sync, person-sync (EN+EU)
- :material-translate: autenticacion/administracion-core-dena, core-dena-administracion (EN+EU)
- :material-translate: ejemplo-end-to-end, limites-api (EN+EU)

---

## v0.4.0 <small>— 2026-08-24</small> { #v040 }

**Base Semantics v2.0 document integration:**

- :material-plus: HTTP Headers: request/response headers, API versioning, security digests
- :material-plus: Consents: principles, regulatory framework (GDPR), lifecycle, format and API
- :material-plus: DenaObjectRef: base type with OID, timestamps and URL
- :material-plus: DENAProtocol: callback URLs, timeouts, HATEOAS
- :material-plus: DENAConsent: legal basis reference in Data-Retrieve messages
- :material-plus: Status: response codes, DENAClientErrDetails, DENAServerErrDetails, DENAAsyncQueueData
- :material-plus: Message Types: DenaFlowDirection, DenaMessageType, DenaInteropRouteDataItem, DenaPersonAndConsentGiven
- :material-plus: UserAgent: format by origin (mobile app, web, CORE, administration)
- :material-plus: Sync Types: DenaInteroperableDataTypeSync, DenaPersonDataSync, DenaPersonMetaDataSyncItem
- :material-refresh: OrgAdminRef extended with orgId, officialId, objectOid, timestamps, url, organisational structure
- :material-refresh: PersonRef extended with personId, objectOid, timestamps, url
- :material-refresh: tipos-dato-base: added Hash (SHA-256) and UserAgent
- :material-refresh: semantica-base/index: full message structure (context, protocol, consent, status, data)
- :material-refresh: mkdocs.yml: navigation updated with new pages
- :material-translate: EN and EU translations for all new and updated pages (76/76)

---

## v0.3.38 <small>— 2026-07-04</small> { #v0338 }

**Documentation improvements:**

- :material-palette: CSS reorganised into numbered files `01`–`06` by responsibility
- :material-refresh: `extra.css` migrated to numbered files; legacy file emptied
- :material-image: Administration logos added to footer (Ayto. Bilbao, Donosti, Vitoria, DFA, DFB, DFG, EUDEL)
- :material-format-size: Footer logo size increased to 60px
- :material-bug: Fixed missing dark mode variables in `01-variables.css`, `02-material-overrides.css` and `06-mermaid-diagrams.css`
- :material-bug: Mass correction `registry` → `register` in `registro-oficial.md` (es/en/eu)
- :material-web: Manrope typography migrated from local font to Google Fonts

---

## v0.3.32 <small>— 2026-06-26</small> { #v0332 }

**Documentation improvements:**

- :material-palette: Full application of DENA corporate colours (#1D3328)
- :material-image: DENA logo resized to 64px for better visibility
- :material-view-grid: "DENA Operations" entry page with visual navigation
- :material-cogs: Consolidation of operational sections in the main menu
- :material-email: Integration of support contact (admin-digital-data-dena@ejie.eus)
- :material-alert: Repository version notices throughout the documentation
- :material-star: Visual consistency with Material Design icons
- :material-navigation: Simplified navigation without emojis
- :material-help: Dedicated contact and support page

---

## v0.3.31 <small>— 2026-06-25</small> { #v0331 }

**Documentation improvements:**

- :material-refresh: Centralised variables updated in `mkdocs-vars.yaml`
- :material-refresh: All footers migrated to `{{ dena.version }}` and `{{ dena.date }}` variables
- :material-refresh: Version headers in semantic documentation using variables
- :material-plus: Improved maintainability: version changes from a single file
- :material-bug: Fixed versioning inconsistencies in documentation

---

## v0.3.26 <small>— 2026-06-11</small> { #v0326 }

**Documentation improvements:**

- :material-plus: Entry page redesigned with Material for MkDocs
- :material-plus: "Getting started" section with installation, communications and mock
- :material-plus: FAQ (Frequently Asked Questions)
- :material-plus: Glossary of terms
- :material-plus: Custom CSS with DENA corporate colours
- :material-plus: Tooltips on technical acronyms (OID, DIR3, SIA...)
- :material-plus: Reusable variables (`mkdocs-vars.yaml`)
- :material-refresh: All pages updated with Material features (admonitions, tabs, mermaid, grid cards)
- :material-refresh: Navigation reorganised with tabs and expandable sections

---

## v0.3.25 <small>— 2026-06-10</small> { #v0325 }

**Content:**

- :material-plus: Complete DATA-RETRIEVE documentation (endpoint, objects, validations, errors, snippets)
- :material-plus: PERSON-SYNC documentation (Pull + Push, endpoints, models)
- :material-plus: METADATA-SYNC documentation (endpoint)
- :material-plus: Data-Retrieve implementation guide
- :material-plus: Interactive mermaid diagrams in semantics
- :material-plus: Updated Postman collections

---

## v0.2.0 <small>— 2026-03-15</small> { #v020 }

**Content:**

- :material-plus: Authentication documentation (Client ↔ DENA, Admin ↔ DENA)
- :material-plus: OAuth2 flow diagrams
- :material-plus: get-token endpoint
- :material-plus: Base semantics (REST Message structure)

---

## v0.1.0 <small>— 2025-12-01</small> { #v010 }

**Content:**

- :material-plus: Initial repository structure
- :material-plus: General architecture (draw.io diagram)
- :material-plus: First data models (DataTypeRef, PersonRef, OrgAdminRef)
- :material-plus: DevTools - DENA Admin Connection Test

---

## Version convention

| Format | Meaning |
|---|---|
| `v0.X.Y` | Pre-release development phase |
| :material-plus: | New content |
| :material-refresh: | Updated content |
| :material-minus: | Removed content |
| :material-bug: | Bug fix |

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
