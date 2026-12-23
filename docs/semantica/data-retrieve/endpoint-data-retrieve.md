# Endpoint DATA-RETRIEVE — Especificación para Administraciones

## Endpoint

```
POST /api/retrieveData
Content-Type: application/json
Accept: application/json
Authorization: Bearer <token> (si OAuth está configurado)
```

!!! note "La ruta la eliges tú"

    DENA **no impone** un path fijo: hará el `POST` contra la **URL que tu administración haya configurado** en DENA. `/api/retrieveData` es solo un ejemplo (el que usa esta documentación). El **conector base** de DENA (`DN01ConnectorController`) lo expone en `/api/connector/retrieveData`, que puedes tomar como referencia. Lo imprescindible es aceptar un `POST` con `application/json`.

---

## Request

La administración recibe del conector DENA un mensaje con dos objetos: `context` (persona, tipo de dato y administración) y `payload` (la petición de recuperación). Estos son los campos que debe leer:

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

**Campos de `context`**

| Campo | Obligatorio | Descripción |
|-------|:-----------:|-------------|
| `context.message.type` | ✅ | Tipo de mensaje: `CLIENT_RETRIEVE_REQ` |
| `context.message.correlationId` | ✅ | Identificador de correlación de los mensajes de esta petición |
| `context.subjectPerson.id` | ✅ | DNI/NIE/NIF de la persona cuyos datos se solicitan |
| `context.dataType.id` | ✅ | Tipo de dato solicitado (ID externo SCREAMING_SNAKE_CASE): `ADMINISTRATIVE_RECORD`, `ADMINISTRATIVE_NOTICE`, `PAYMENT_ONE_OFF_PAYMENT`, `PAYMENT_DIRECT_DEBIT_PAYMENT`, `SCHEDULE`, `PERSON_DATA`, `PERSON_CREDENTIAL`, `PERSON_CREDENTIAL_FOR_BASQUE_LANGUAGE_DEGREE`, `ECONOMIC_BENEFIT`, `ADMINISTRATIVE_LEDGER`, `ADMINISTRATIVE_PERSON_REGISTER`, y variantes de registro de persona, `PERSON_ENROLLMENT`, `PERSON_ACADEMIC_ENROLLMENT`, `PERSON_MEDICAL_DATA`. Ver [catálogo completo](../semantica-base/modelo/data-type-ref.md) |
| `context.destinationAdmin.id` | ✅ | Identificador de la administración de destino (la que sirve los datos) |
| `context.originAdmin.id` | ❌ | Origen de la petición: el conector DENA (valor `dena_connector`) |

**Campos de `payload`**

El `payload` corresponde a la clase `DN00DataRetrieveRequest`.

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

| Campo | Obligatorio | Descripción |
|-------|:-----------:|-------------|
| `payload.dataType.id` | ✅ | Tipo de dato solicitado (igual que `context.dataType.id`) |
| `payload.admin.id` | ✅ | Administración que sirve los datos (igual que `context.destinationAdmin.id`) |
| `payload.person.id` | ✅ | Persona cuyos datos se solicitan (igual que `context.subjectPerson.id`) |
| `payload.clientInstallment` | ✅ | Identificador de la instalación cliente que origina la petición |
| `payload.dataOriginInstanceId` | ❌ | Identificador de la instancia del origen de datos |
| `payload.page` | ❌ | Paginación: `firstItemPosition` es la posición del primer elemento y `numberOfItemsToBeReturned` cuántos se piden. La respuesta devuelve el total en `itemsPagingContext` |
| `payload.coldStart` | ❌ | `true` cuando la recuperación de ese tipo de dato se hace por un registro SRMD de coldstart y no por un SRMD enviado por la administración ([arranque en frío](../../arquitectura/configuracion.md)). Si no viene o es `null`, es una petición normal. Ver [persona no registrada](#response-sin-datos-http-200). Desde la versión 0.5.41 |

!!! info "Nombres de los campos"

    En `context` los campos se llaman `subjectPerson`, `dataType` y `destinationAdmin` (**no** `administration`). En `payload` se llaman `person`, `dataType` y `admin`. Para implementar el endpoint basta con leer `context.subjectPerson.id` y `context.dataType.id` (y `context.destinationAdmin.id` si sirves varias administraciones).

---

## Response exitosa (HTTP 200)

> Estado de la respuesta: `code` (`DN00InteropResponseStatus`), `errorId` y `details`. Ver [Status](../semantica-base/modelo/status.md)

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

> **Estructura de la respuesta** (`DN00DataRetrieveResponseFromAdmin`): `code` va a nivel raíz, junto a `context` y `payload`. Dentro de `payload`:
>
> - `dataItems`: array donde **cada elemento envuelve el objeto de negocio en `data`** (`DN00DataRetrievedFromAdmin`). Puede llevar un `proposedScheduleItems` opcional con citas que la administración propone mostrar al cliente.
> - `itemsPagingContext` (opcional, para la paginación): `totalItemsCount` es el total de elementos disponibles y `startPosition` la posición del primer elemento devuelto. Ambos son enteros.

## Response sin datos (HTTP 200)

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

!!! note "Si la persona no está en tu sistema, responde lo mismo"

    `200` con `dataItems: []`. No respondas `404`: DENA lo trata como error y la app/web recibirá un fallo.

    - Con `coldStart: true` es normal: la persona acaba de darse de alta y puede que aún no te haya llegado por [Person-Sync Push](../person-sync/push.md).
    - Sin `coldStart`, la petición viene de un SRMD que enviaste tú, así que la persona de DENA debería estar ya almacenada en tu sistema. Registra el `oid` de la persona y revisa en tus logs la sincronización de personas.

## Response de error (HTTP 4xx/5xx)

Solo si tu sistema no puede atender la petición (por ejemplo, la base de datos no está disponible):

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
  "details": { "details": "No se ha podido acceder a la base de datos" }
}
```

!!! warning "DENA solo mira el código HTTP"

    `200` es correcto; cualquier otro código (incluidos otros `2xx`) es un error. DENA no lee el cuerpo de los errores ni el campo `code`: un `200` con `code: "CLIENT_ERR"` se toma como correcto.

## Códigos de estado (`code`)

`code` es informativo. Rellénalo según el código HTTP que devuelves:

| Código | HTTP | Cuándo |
|--------|:----:|--------|
| `OK` | `200` | Petición atendida, con o sin datos |
| `CLIENT_ERR` | `4xx` | Petición que tu sistema no puede procesar (por ejemplo, malformada) |
| `SERVER_ERR` | `5xx` | Error interno de tu sistema |

---

## Tipos de objeto en `dataItems[].data`

Cada elemento del array `dataItems` envuelve el objeto de negocio en su campo `data`. Ese objeto hereda los [campos comunes](./data/campos-comunes.md) (`oid`, `id`, `urls`, `originAdmin`, `aboutPerson`, `participatingOrgUnits`) y añade campos específicos según su tipo:

| `type` | Objeto | Documentación |
|--------|--------|---------------|
| `administrativeServiceProcedureRecord` | Expediente | [expediente.md](./data/expediente.md) |
| `administrativeNotice` | Notificación | [notificacion.md](./data/notificacion.md) |
| `oneOffPayment` | Pago único | [pago.md](./data/pago.md) |
| `directDebitPayment` | Domiciliación | [pago.md](./data/pago.md) |
| `scheduleItem` | Cita | [cita.md](./data/cita.md) |
| `personData` | Datos de persona | [persona.md](./data/persona.md) |
| `personCredential` · `personCredentialForBasqueLanguageDegree` | Credencial de persona | [credencial-persona.md](./data/credencial-persona.md) |
| `economicBenefit` | Beneficio económico | [beneficio-economico.md](./data/beneficio-economico.md) |
| `administrativeLedger` | Libro registro (Entradas/Salidas) | [libro-registro.md](./data/libro-registro.md) |
| `administrativePersonRegister` · `administrativePersonRegisterForHousingPEV` · `administrativePersonRegisterForLastWill` · `administrativePersonRegisterForRevisionPEV` | Registro de persona | [registro-persona.md](./data/registro-persona.md) |
| `personEnrollment` · `personAcademicEnrollment` | Matrícula | [matricula.md](./data/matricula.md) |
| `personMedicalData` | Datos médicos | [datos-medicos.md](./data/datos-medicos.md) |

Objetos auxiliares referenciados:

| Objeto | Documentación |
|--------|---------------|
| Servicio / Procedimiento | [servicio-administrativo.md](./data/servicio-administrativo.md) |
| Unidad Orgánica | [unidad-organica.md](./data/unidad-organica.md) |
| Campos comunes (base) | [campos-comunes.md](./data/campos-comunes.md) |

---

## Ejemplo — Notificación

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

## Ejemplo — Pago único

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

## Ejemplo — Libro Registro (Entradas/Salidas)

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

## Ejemplo — Cita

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

## Ejemplo — Domiciliación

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

## Autenticación

El conector DENA autentica la llamada según la configuración de seguridad de la administración:

| Tipo | Qué envía el conector |
|------|-----------------------|
| OAuth2 | `Authorization: Bearer <access_token>`. El token se obtiene en el endpoint del proveedor de identidad (IdP) con el `clientId` y el secreto configurados |
| Bearer | `Authorization: Bearer <token>` con un token fijo configurado |
| Basic | `Authorization: Basic <credenciales>` |
| API key | La clave en la cabecera cuyo nombre se configure |

Si no hay configuración de seguridad, no se envía ninguna cabecera de autenticación.

---

## Códigos HTTP

| Código | Significado |
|--------|-------------|
| `200` | Datos devueltos correctamente (puede ser lista vacía) |
| `400` | Petición malformada o parámetros inválidos |
| `401` | No autorizado (token inválido o expirado) |
| `403` | Prohibido (sin permisos) |
| `404` | No usar. Sin datos o persona no registrada: `200` con `dataItems: []` |
| `500` | Error interno |
| `503` | Servicio no disponible |

---

## Requisitos para la administración

1. Exponer un endpoint `POST` que acepte y devuelva `application/json` en la URL que hayas configurado en DENA (el conector base de referencia lo publica en `/api/connector/retrieveData`)
2. Interpretar `context.subjectPerson.id` para identificar a la persona
3. Interpretar `context.dataType.id` para filtrar el tipo de datos
4. Devolver los objetos en el formato del modelo semántico
5. Incluir textos multiidioma (castellano y euskera como mínimo)
6. Incluir URLs de acceso a la sede electrónica cuando sea posible
7. Respetar los códigos HTTP estándar
8. Devolver `200` con `dataItems: []` si no hay datos o la persona no está en tu sistema (nunca `404`)
9. Responder en menos de 10 segundos. DENA espera 10 segundos por intento y 30 en total. Si no respondes a tiempo o devuelves `500`, `502`, `503` o `504` (también `408`, `425` y `429`), DENA reintenta (hasta 3 intentos en total), así que la misma petición puede llegar más de una vez. El resto de errores no se reintentan
10. Usar `code: "OK"` con `200`, `CLIENT_ERR` con `4xx` y `SERVER_ERR` con `5xx`

---

## Documentación relacionada

| Documento | Contenido |
|-----------|----------|
| [campos-comunes.md](./data/campos-comunes.md) | Campos heredados por todos los objetos (`oid`, `id`, `urls`, `originAdmin`, `aboutPerson`, `participatingOrgUnits`) |
| [expediente.md](./data/expediente.md) | Expediente administrativo |
| [notificacion.md](./data/notificacion.md) | Notificación / comunicación |
| [libro-registro.md](./data/libro-registro.md) | Libro registro (Entradas/Salidas) |
| [pago.md](./data/pago.md) | Pago único y domiciliación |
| [cita.md](./data/cita.md) | Cita previa / elemento de agenda |
| [servicio-administrativo.md](./data/servicio-administrativo.md) | Servicio y procedimiento |
| [unidad-organica.md](./data/unidad-organica.md) | Unidad organizativa |
| [validaciones.md](./validaciones.md) | Reglas de formato y validación |
| [errores-troubleshooting.md](./errores-troubleshooting.md) | Guía de errores comunes |










<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
