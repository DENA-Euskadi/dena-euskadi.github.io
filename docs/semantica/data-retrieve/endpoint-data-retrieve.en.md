# Endpoint DATA-RETRIEVE — Specification for Administrations

## Endpoint

```
POST /api/retrieveData
Content-Type: application/json
Accept: application/json
Authorization: Bearer <token> (if OAuth is configured)
```

!!! note "You choose the route"

    DENA does **not** impose a fixed path: it will `POST` to the **URL your administration configured** in DENA. `/api/retrieveData` is only an example (the one this documentation uses). The DENA **base connector** (`DN01ConnectorController`) exposes it at `/api/connector/retrieveData`, which you can take as a reference. What matters is accepting a `POST` with `application/json`.

---

## Request

The administration receives from the DENA connector a message with two objects: `context` (person, data type and administration) and `payload` (the retrieval request). These are the fields it must read:

```json
{
  "context": {
    "message": { "type": "CLIENT_RETRIEVE_REQ", "correlationId": "550e8400-e29b-41d4-a716-446655440000" },
    "originAdmin": { "id": "dena_connector" },
    "destinationAdmin": { "id": "ADMIN-001" },
    "subjectPerson": { "id": "12345678A" },
    "dataType": { "id": "ADMINISTRATIVE_RECORD" }
  },
  "payload": {
    "dataType": { "id": "ADMINISTRATIVE_RECORD" },
    "admin": { "id": "ADMIN-001" },
    "person": { "id": "12345678A" },
    "clientInstallment": "ED4576E0-DF47-4D2F-B039-A91228B3F09E",
    "dataOriginInstanceId": "DEFAULT",
    "page": { "firstItemPosition": 0, "numberOfItemsToBeReturned": 50 },
    "coldStart": true
  }
}
```

**`context` fields**

| Field | Mandatory | Description |
|-------|:-----------:|-------------|
| `context.message.type` | ✅ | Message type: `CLIENT_RETRIEVE_REQ` |
| `context.message.correlationId` | ✅ | Correlation identifier of the messages of this request |
| `context.subjectPerson.id` | ✅ | DNI/NIE/NIF of the person whose data is requested |
| `context.dataType.id` | ✅ | Requested data type (external ID, SCREAMING_SNAKE_CASE): `ADMINISTRATIVE_RECORD`, `ADMINISTRATIVE_NOTICE`, `PAYMENT_ONE_OFF_PAYMENT`, `PAYMENT_DIRECT_DEBIT_PAYMENT`, `SCHEDULE`, `PERSON_DATA`, `PERSON_CREDENTIAL`, `PERSON_CREDENTIAL_FOR_BASQUE_LANGUAGE_DEGREE`, `ECONOMIC_BENEFIT`, `ADMINISTRATIVE_LEDGER`, `ADMINISTRATIVE_PERSON_REGISTER`, and person register variants, `PERSON_ENROLLMENT`, `PERSON_ACADEMIC_ENROLLMENT`, `PERSON_MEDICAL_DATA`. See [full catalogue](../semantica-base/modelo/data-type-ref.md) |
| `context.destinationAdmin.id` | ✅ | Identifier of the destination administration (the one that serves the data) |
| `context.originAdmin.id` | ❌ | Request origin: the DENA connector (value `dena_connector`) |

**`payload` fields**

The `payload` corresponds to the `DN00DataRetrieveRequest` class.

??? note "DN00DataRetrieveRequest.java"

    ```java
    package dena.api.interop.syncandretrieve.model.retrieve;

    import dena.api.common.model.client.DN00ResultPage;
    import dena.api.common.model.oids.interopconfig.DN00InteropConfigIDs.DN00DataOriginInstanceID;
    import dena.api.common.model.oids.interopconfig.DN00InteropConfigIDs.DN00DataTypeID;
    import dena.api.common.model.oids.interopconfig.DN00InteropConfigOIDs.DN00DataTypeOID;
    import dena.api.common.model.oids.orgconfig.DN00OrgConfigIDs.DN00OrgAdminID;
    import dena.api.common.model.oids.orgconfig.DN00OrgConfigOIDs.DN00OrgAdminOID;
    import dena.api.common.model.oids.person.DN00PersonID;
    import dena.api.common.model.oids.person.DN00PersonOIDs.DN00PersonOID;
    import dena.api.common.model.oids.security.DN00SecurityOIDs.DN00ClientInstallmentOID;
    import dena.api.common.model.refs.interopconfig.DN00DataTypeRef;
    import dena.api.common.model.refs.orgconfig.DN00OrgAdminRef;
    import dena.api.common.model.refs.person.DN00PersonRef;
    import dena.api.interop.syncandretrieve.model.base.DN00IsInteropSyncAndRetrieveModelObject;
    import lombok.Getter;
    import r01f.objectstreamer.annotations.MarshallField;
    import r01f.objectstreamer.annotations.MarshallType;
    import r01f.validation.ObjectValidationResult;
    import r01f.validation.SelfValidates;

    /**
     * Request to retrieve data for a given person and data type
     *
     * <p>Sample usage:</p>
     * <pre>{@code
     *     DN00DataRetrieveRequest request = DN00DataRetrieveRequestBuilder.retrieveDataType(dataTypeRef)
     *                                                                     .atDataOriginInstallment(dataOriginInstallmentOid)
     *                                                                        .fromAdmin(adminRef)
     *                                                                        .forPerson(personRef)
     *                                                                        .usingClientInstallment(clientInstallmentOid)
     *                                                                        .build();
     *
     *     // Optional paging variant
     *     DN00DataRetrieveRequest pagedRequest = DN00DataRetrieveRequestBuilder.retrieveDataType(dataTypeRef)
     *                                                                             .atDataOriginInstallment(dataOriginInstallmentOid)
     *                                                                             .fromAdmin(adminRef)
     *                                                                             .forPerson(personRef)
     *                                                                             .usingClientInstallment(clientInstallmentOid)
     *                                                                             .withPage(page)
     *                                                                             .build();
     * }
     * </pre>
     */
    @MarshallType(as="dataRetrieveRequest")
    public record DN00DataRetrieveRequest(// --- The data to be retrieved
                                          @MarshallField(as="dataType")
                                          @Getter DN00DataTypeRef dataType,

                                          // --- The [data origin] instance
                                          @Getter DN00DataOriginInstanceID dataOriginInstanceId,

                                          @MarshallField(as="admin")
                                          @Getter DN00OrgAdminRef admin,

                                          @MarshallField(as="person")
                                          @Getter DN00PersonRef person,

                                          // --- The [client installment] from which the request is issued
                                          @MarshallField(as="clientInstallment")
                                          @Getter DN00ClientInstallmentOID clientInstallmentOid,

                                          // --- paging (when needed)
                                          @MarshallField(as="page")
                                          @Getter DN00ResultPage page,

                                          // --- Flag to indicate to the administration if this is a cold start request
                                          @MarshallField(as="coldStart")
                                          @Getter Boolean coldStart)
       implements DN00IsInteropSyncAndRetrieveModelObject,
                     SelfValidates<DN00DataRetrieveRequest> {
    /////////////////////////////////////////////////////////////////////////////////////////
    //    CONSTRUCTOR
    /////////////////////////////////////////////////////////////////////////////////////////
        public DN00DataRetrieveRequest(final DN00DataTypeRef dataType,final DN00DataOriginInstanceID dataOriginInstanceId,final DN00OrgAdminRef admin,final DN00PersonRef person,
                                       final DN00ClientInstallmentOID clientInstallmentOid) {
            this(dataType,dataOriginInstanceId,admin,person,
                 clientInstallmentOid,
                 null, null);    // first row num and number of rows not set
        }
        public DN00DataRetrieveRequest(final DN00DataTypeOID dataTypeOid,final DN00DataOriginInstanceID dataOriginInstanceId,final DN00OrgAdminOID adminOid,final DN00PersonOID personOid,
                                       final DN00ClientInstallmentOID clientInstallmentOid) {
            this(new DN00DataTypeRef(dataTypeOid),dataOriginInstanceId,new DN00OrgAdminRef(adminOid),new DN00PersonRef(personOid),
                 clientInstallmentOid);
        }
        public DN00DataRetrieveRequest(final DN00DataTypeID dataTypeId,final DN00DataOriginInstanceID dataOriginInstanceId,final DN00OrgAdminID adminId,final DN00PersonID personId,
                                        final DN00ClientInstallmentOID clientInstallmentOid) {
            this(new DN00DataTypeRef(dataTypeId),dataOriginInstanceId,new DN00OrgAdminRef(adminId),new DN00PersonRef(personId),
                 clientInstallmentOid);
        }
        public DN00DataRetrieveRequest(final DN00DataRetrieveRequest dataRetrieveRequest, final boolean coldStart) {
            this(dataRetrieveRequest.getDataType(),
                 dataRetrieveRequest.getDataOriginInstanceId(),
                 dataRetrieveRequest.getAdmin(),
                 dataRetrieveRequest.getPerson(),
                 dataRetrieveRequest.getClientInstallmentOid(),
                 dataRetrieveRequest.getPage(),
                 coldStart);
        }
    /////////////////////////////////////////////////////////////////////////////////////////
    //    GETTERS
    /////////////////////////////////////////////////////////////////////////////////////////
    // --- Person
        public DN00PersonOID getPersonOid() {
            return this.person != null ? this.person.getOid() : null;
        }
        public DN00PersonID getPersonId() {
            return this.person != null ? this.person.getId() : null;
        }
    // --- Data Type
        public DN00DataTypeOID getDataTypeOid() {
            return this.dataType != null ? this.dataType.getOid() : null;
        }
        public DN00DataTypeID getDataTypeId() {
            return this.dataType != null ? this.dataType.getId() : null;
        }
    // --- Admin
        public DN00OrgAdminOID getAdminOid() {
            return this.admin != null ? this.admin.getOid() : null;
        }
        public DN00OrgAdminID getAdminId() {
            return this.admin != null ? this.admin.getId() : null;
        }
    // --- paging
        public int getRequestedFirstItemPosition() {
            return this.page != null ? this.page.getFirstItemPosition() : 0;
        }
        public int getRequestedNumberOfItems() {
            return this.page != null ? this.page.getNumberOfItemsToBeReturned() : 0;
        }
    /////////////////////////////////////////////////////////////////////////////////////////
    //    VALIDATION
    /////////////////////////////////////////////////////////////////////////////////////////
        @Override
        public ObjectValidationResult<DN00DataRetrieveRequest> validate() {
            return DN00DataRetrieveObjectsValidators.createDataRetrieveRequestValidator()
                                                    .validate(this);
        }
        public boolean isValid() {
            return this.validate()
                       .isValid();
        }
    }
    ```

| Field | Mandatory | Description |
|-------|:-----------:|-------------|
| `payload.dataType.id` | ✅ | Requested data type (same as `context.dataType.id`) |
| `payload.admin.id` | ✅ | Administration that serves the data (same as `context.destinationAdmin.id`) |
| `payload.person.id` | ✅ | Person whose data is requested (same as `context.subjectPerson.id`) |
| `payload.clientInstallment` | ✅ | Identifier of the client installation that originates the request |
| `payload.dataOriginInstanceId` | ❌ | Identifier of the data origin instance |
| `payload.page` | ❌ | Pagination: `firstItemPosition` is the position of the first item and `numberOfItemsToBeReturned` is how many are requested. The response returns the total in `itemsPagingContext` |
| `payload.coldStart` | ❌ | `true` when the retrieval of that data type is triggered by a coldstart SRMD record and not by an SRMD sent by the administration ([cold start](../../arquitectura/configuracion.md)). If absent or `null`, it is a normal request. See [person not registered](#response-with-no-data-http-200). Since version 0.5.41 |

!!! info "Field names"

    In `context` the fields are named `subjectPerson`, `dataType` and `destinationAdmin` (**not** `administration`). In `payload` they are named `person`, `dataType` and `admin`. To implement the endpoint it is enough to read `context.subjectPerson.id` and `context.dataType.id` (and `context.destinationAdmin.id` if you serve several administrations).

---

## Successful response (HTTP 200)

> Response status: `code` (`DN00InteropResponseStatus`), `errorId` and `details`. See [Status](../semantica-base/modelo/status.md)

```json
{
  "context": {
    "message": {
      "type": "CLIENT_RETRIEVE_RESP",
      "correlationId": "550e8400-e29b-41d4-a716-446655440000"
    }
  },
  "code": "OK",
  "payload": {
    "dataItems": [
      {
        "data": {
          "type": "administrativeServiceProcedureRecord",
          "oid": "EXP-OID-001",
          "id": "EXP-2024-00123",
          "lastChangedAt": "2024-06-01T14:00:00Z",
          "urls": [
            { "value": "https://sede.miadmin.eus/expediente/EXP-2024-00123", "lang": "SPANISH", "tags": ["default"] }
          ],
          "originAdmin": { "id": "ADMIN-001" },
          "aboutPerson": { "id": "12345678A" },
          "service": {
            "nameByLanguage": { "SPANISH": "Licencias de actividad", "BASQUE": "Jarduera-lizentziak" }
          },
          "procedure": {
            "nameByLanguage": { "SPANISH": "Solicitud de licencia de apertura", "BASQUE": "Irekiera-lizentzia eskaera" }
          },
          "applicationData": {
            "date": "2024-03-14T09:00:00Z",
            "ledgerId": "REG-2024-00123"
          },
          "recordData": {
            "createdAt": "2024-03-15T10:30:00Z",
            "lastModifiedAt": "2024-06-01T14:00:00Z",
            "state": {
              "stateCode": "IN_PROGRESS",
              "description": { "SPANISH": "En tramitación", "BASQUE": "Izapidetzen" }
            },
            "interestedParty": { "personId": "12345678A", "displayName": "Juan García" }
          }
        },
        "proposedScheduleItems": []
      }
    ],
    "itemsPagingContext": null
  }
}
```

> **Response structure** (`DN00DataRetrieveResponseFromAdmin`): `code` is at root level, next to `context` and `payload`. Inside `payload`:
>
> - `dataItems`: array where **each element wraps the business object in `data`** (`DN00DataRetrievedFromAdmin`). It may carry an optional `proposedScheduleItems` with appointments the administration proposes to show to the client.
> - `itemsPagingContext` (optional, for pagination): `totalItemsCount` is the total number of available items and `startPosition` is the position of the first returned item. Both are integers.

## Response with no data (HTTP 200)

```json
{
  "context": {
    "message": {
      "type": "CLIENT_RETRIEVE_RESP",
      "correlationId": "550e8400-e29b-41d4-a716-446655440000"
    }
  },
  "code": "OK",
  "payload": { "dataItems": [] }
}
```

!!! note "If the person is not in your system, respond the same way"

    `200` with `dataItems: []`. Do not respond `404`: DENA treats it as an error and the app/web will receive a failure.

    - With `coldStart: true` this is expected: the person has just enrolled and may not have reached you yet through [Person-Sync Push](../person-sync/push.md).
    - Without `coldStart`, the request comes from an SRMD you sent, so the DENA person should already be stored in your system. Log the person's `oid` and check the person synchronization in your logs.

## Error response (HTTP 4xx/5xx)

Only when your system cannot handle the request (for example, the database is not available):

```json
{
  "context": {
    "message": {
      "type": "CLIENT_RETRIEVE_RESP",
      "correlationId": "550e8400-e29b-41d4-a716-446655440000"
    }
  },
  "code": "SERVER_ERR",
  "errorId": "DATABASE_UNAVAILABLE",
  "details": { "details": "Could not access the database" }
}
```

!!! warning "DENA only looks at the HTTP code"

    `200` is success; any other code (including other `2xx`) is an error. DENA does not read the body of errors or the `code` field: a `200` with `code: "CLIENT_ERR"` is taken as success.

## Status codes (`code`)

`code` is informative. Fill it in according to the HTTP code you return:

| Code | HTTP | When |
|--------|:----:|--------|
| `OK` | `200` | Request handled, with or without data |
| `CLIENT_ERR` | `4xx` | Request your system cannot process (for example, malformed) |
| `SERVER_ERR` | `5xx` | Internal error in your system |

---

## Object types in `dataItems[].data`

Each element in the `dataItems` array wraps the business object in its `data` field. That object inherits the [common fields](./data/campos-comunes.md) (`oid`, `id`, `urls`, `originAdmin`, `aboutPerson`, `participatingOrgUnits`) and adds specific fields depending on its type:

| `type` | Object | Documentation |
|--------|--------|---------------|
| `administrativeServiceProcedureRecord` | Record | [expediente.md](./data/expediente.md) |
| `administrativeNotice` | Notification | [notificacion.md](./data/notificacion.md) |
| `oneOffPayment` | One-off payment | [pago.md](./data/pago.md) |
| `directDebitPayment` | Direct debit | [pago.md](./data/pago.md) |
| `scheduleItem` | Appointment | [cita.md](./data/cita.md) |
| `personData` | Person data | [persona.md](./data/persona.md) |
| `personCredential` · `personCredentialForBasqueLanguageDegree` | Person credential | [credencial-persona.md](./data/credencial-persona.md) |
| `economicBenefit` | Economic benefit | [beneficio-economico.md](./data/beneficio-economico.md) |
| `administrativeLedger` | Administrative ledger (Entry/Exit) | [libro-registro.md](./data/libro-registro.md) |
| `administrativePersonRegister` · `administrativePersonRegisterForHousingPEV` · `administrativePersonRegisterForLastWill` · `administrativePersonRegisterForRevisionPEV` | Person register | [registro-persona.md](./data/registro-persona.md) |
| `personEnrollment` · `personAcademicEnrollment` | Enrollment | [matricula.md](./data/matricula.md) |
| `personMedicalData` | Medical data | [datos-medicos.md](./data/datos-medicos.md) |

Referenced auxiliary objects:

| Object | Documentation |
|--------|---------------|
| Service / Procedure | [servicio-administrativo.md](./data/servicio-administrativo.md) |
| Organizational Unit | [unidad-organica.md](./data/unidad-organica.md) |
| Common fields (base) | [campos-comunes.md](./data/campos-comunes.md) |

---

## Example — Notification

```json
{
  "type": "administrativeNotice",
  "oid": "NOT-OID-001",
  "id": "NOT-2024-00456",
  "lastChangedAt": "2024-05-20T09:00:00.000000Z",
  "typeNotice": "OFFICIAL_NOTICE",
  "record": { "oid": "EXP-OID-001", "id": "EXP-2024-00123" },
  "issuedAt": "2024-05-20T09:00:00Z",
  "readAt": null,
  "state": "PENDING_TO_BE_READ_BY_DESTINATION",
  "subjectByLanguage": { "SPANISH": "Resolución de concesión de ayuda", "BASQUE": "Laguntza emateko ebazpena" },
  "urls": [{ "value": "https://sede.miadmin.eus/notificacion/NOT-2024-00456", "lang": "SPANISH", "tags": ["default"] }]
}
```

## Example — One-off payment

```json
{
  "type": "oneOffPayment",
  "oid": "PAY-OID-001",
  "id": "PAY-2024-00321",
  "lastChangedAt": "2024-06-30T00:00:00.000000Z",
  "record": { "oid": "EXP-OID-001", "id": "EXP-2024-00123" },
  "paymentType": "ONE_OFF_PAYMENT",
  "paymentSubjectByLanguage": { "SPANISH": "Tasa por licencia de actividad", "BASQUE": "Jarduera-lizentziaren tasa" },
  "paymentDates": { "dueDate": "2024-06-30", "surchargedAt": "2024-07-15", "paidAt": null },
  "format": "502",
  "amount": { "amount": 45.50, "currency": "EUR" },
  "amountIfSurcharged": { "amount": 50.05, "currency": "EUR" },
  "data": { "forStatus": "PENDING", "at": null, "medium": null, "device": null },
  "urls": [{ "value": "https://pago.miadmin.eus/pay/PAY-2024-00321", "lang": "SPANISH", "tags": ["payment"] }]
}
```

## Example — Administrative Ledger (Entry/Exit)

```json
{
  "type": "administrativeLedger",
  "oid": "LED-OID-001",
  "id": "LED-2024-00789",
  "lastChangedAt": "2026-08-19T08:07:56.742Z",
  "record": { "oid": "EXP-OID-001", "id": "EXP-2024-00123" },
  "registeredAt": "2024-04-10T08:30:00Z",
  "entryDirection": { "stateCode": "ENTRY", "description": { "SPANISH": "Entrada", "BASQUE": "Sarrera" } },
  "subjectByLanguage": {
    "SPANISH": "Solicitud de licencia de obras",
    "BASQUE": "Obra-lizentzia eskaera"
  },
  "urls": [
    { "id": "main", "tags": ["default"], "value": "https://sede.miadmin.eus/registro/LED-2024-00789" }
  ]
}
```

## Example — Appointment

```json
{
  "type": "scheduleItem",
  "oid": "SCHED-OID-001",
  "id": "CITA-2024-00050",
  "lastChangedAt": "2024-07-15T10:30:00.000000Z",
  "year": "2024",
  "monthOfYear": "7",
  "dayOfMonth": "15",
  "hourOfDay": "10",
  "minuteOfHour": "30",
  "durationMinutes": 30,
  "priority": "NORMAL",
  "subject": { "SPANISH": "Cita previa para renovación de DNI", "BASQUE": "NAN berritzeko aurretiko hitzordua" },
  "urls": [{ "value": "https://sede.miadmin.eus/citas/CITA-2024-00050", "lang": "SPANISH", "tags": ["default"] }]
}
```

## Example — Direct debit

```json
{
  "type": "directDebitPayment",
  "oid": "DD-OID-001",
  "id": "DD-2024-00100",
  "lastChangedAt": "2024-06-01T00:00:00.000000Z",
  "record": { "oid": "EXP-OID-001", "id": "EXP-2024-00123" },
  "paymentType": "DIRECT_DEBIT",
  "paymentSubjectByLanguage": { "SPANISH": "Cuota mensual guardería", "BASQUE": "Haur-eskolako hileko kuota" },
  "directDebitData": {
    "startedAt": "2024-01-15",
    "expiresAt": null,
    "frequency": "MONTHLY",
    "medium": "DIRECT_DEBIT",
    "mediumHint": "2100 ***** 051332"
  },
  "nextChargeAt": "2024-07-01",
  "nextChargeAmountInEuro": 120.00,
  "paymentStatus": "ACTIVE",
  "history": [
    { "at": "2024-06-01", "amountInEuro": 120.00 }
  ]
}
```

---

## Authentication

The DENA connector authenticates the call according to the administration's security configuration:

| Type | What the connector sends |
|------|--------------------------|
| OAuth2 | `Authorization: Bearer <access_token>`. The token is obtained from the identity provider (IdP) endpoint with the configured `clientId` and secret |
| Bearer | `Authorization: Bearer <token>` with a fixed configured token |
| Basic | `Authorization: Basic <credentials>` |
| API key | The key in the header whose name is configured |

If there is no security configuration, no authentication header is sent.

---

## HTTP codes

| Code | Meaning |
|--------|-------------|
| `200` | Data returned successfully (can be an empty list) |
| `400` | Malformed request or invalid parameters |
| `401` | Unauthorized (invalid or expired token) |
| `403` | Forbidden (no permissions) |
| `404` | Do not use. No data or person not registered: `200` with `dataItems: []` |
| `500` | Internal error |
| `503` | Service unavailable |

---

## Requirements for the administration

1. Expose a `POST` endpoint that accepts and returns `application/json` at the URL you configured in DENA (the reference base connector publishes it at `/api/connector/retrieveData`)
2. Interpret `context.subjectPerson.id` to identify the person
3. Interpret `context.dataType.id` to filter the data type
4. Return objects in the semantic model format
5. Include multilingual texts (Spanish and Basque as a minimum)
6. Include URLs to the electronic office when possible
7. Respect standard HTTP codes
8. Return `200` with `dataItems: []` if there is no data or the person is not in your system (never `404`)
9. Respond in less than 10 seconds. DENA waits 10 seconds per attempt and 30 in total. If you do not respond in time or return `500`, `502`, `503` or `504` (also `408`, `425` and `429`), DENA retries (up to 3 attempts in total), so the same request may arrive more than once. Other errors are not retried
10. Use `code: "OK"` with `200`, `CLIENT_ERR` with `4xx` and `SERVER_ERR` with `5xx`

---

## Related documentation

| Document | Content |
|-----------|----------|
| [campos-comunes.md](./data/campos-comunes.md) | Fields inherited by all objects (`oid`, `id`, `urls`, `originAdmin`, `aboutPerson`, `participatingOrgUnits`) |
| [expediente.md](./data/expediente.md) | Administrative record |
| [notificacion.md](./data/notificacion.md) | Notification / communication |
| [libro-registro.md](./data/libro-registro.md) | Administrative ledger (Entry/Exit) |
| [pago.md](./data/pago.md) | One-off payment and direct debit |
| [cita.md](./data/cita.md) | Appointment / schedule item |
| [servicio-administrativo.md](./data/servicio-administrativo.md) | Service and procedure |
| [unidad-organica.md](./data/unidad-organica.md) | Organizational unit |
| [validaciones.md](./validaciones.md) | Format and validation rules |
| [errores-troubleshooting.md](./errores-troubleshooting.md) | Common errors guide |










<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
