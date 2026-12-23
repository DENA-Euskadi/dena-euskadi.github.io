# DATA-RETRIEVE Endpoint-a — Administrazioentzako Espezifikazioa

## Endpoint-a

```
POST /api/retrieveData
Content-Type: application/json
Accept: application/json
Authorization: Bearer <token> (OAuth konfiguratuta badago)
```

!!! note "Bidea zuk aukeratzen duzu"

    DENAk **ez** du bide finkorik ezartzen: zure administrazioak DENAn **konfiguratu duen URLera** egingo du `POST`-a. `/api/retrieveData` adibide bat besterik ez da (dokumentazio honek erabiltzen duena). DENAren **oinarrizko konektoreak** (`DN01ConnectorController`) `/api/connector/retrieveData`-n erakusten du, erreferentzia gisa har dezakezuna. Ezinbestekoa dena `application/json`-ekin `POST` bat onartzea da.

---

## Eskaera

Administrazioak DENA konektoretik bi objektuko mezu bat jasotzen du: `context` (pertsona, datu-mota eta administrazioa) eta `payload` (berreskuratze-eskaera). Hauek dira irakurri behar dituen eremuak:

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

**`context`-eko eremuak**

| Eremua | Nahitaezkoa | Deskribapena |
|-------|:-----------:|-------------|
| `context.message.type` | ✅ | Mezu-mota: `CLIENT_RETRIEVE_REQ` |
| `context.message.correlationId` | ✅ | Eskaera honetako mezuen korrelazio-identifikatzailea |
| `context.subjectPerson.id` | ✅ | Datuak eskatzen diren pertsonaren DNI/NIE/NIF |
| `context.dataType.id` | ✅ | Eskatutako datu-mota (ID kanpokoa SCREAMING_SNAKE_CASE): `ADMINISTRATIVE_RECORD`, `ADMINISTRATIVE_NOTICE`, `PAYMENT_ONE_OFF_PAYMENT`, `PAYMENT_DIRECT_DEBIT_PAYMENT`, `SCHEDULE`, `PERSON_DATA`, `PERSON_CREDENTIAL`, `PERSON_CREDENTIAL_FOR_BASQUE_LANGUAGE_DEGREE`, `ECONOMIC_BENEFIT`, `ADMINISTRATIVE_LEDGER`, `ADMINISTRATIVE_PERSON_REGISTER`, eta pertsona erregistroaren aldaerak, `PERSON_ENROLLMENT`, `PERSON_ACADEMIC_ENROLLMENT`, `PERSON_MEDICAL_DATA`. Ikusi [katalogo osoa](../semantica-base/modelo/data-type-ref.md) |
| `context.destinationAdmin.id` | ✅ | Helmugako administrazioaren identifikatzailea (datuak zerbitzatzen dituena) |
| `context.originAdmin.id` | ❌ | Eskaeraren jatorria: DENA konektorea (`dena_connector` balioa) |

**`payload`-eko eremuak**

`payload`-ak `DN00DataRetrieveRequest` klasea du oinarri.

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

| Eremua | Nahitaezkoa | Deskribapena |
|-------|:-----------:|-------------|
| `payload.dataType.id` | ✅ | Eskatutako datu-mota (`context.dataType.id`-ren berbera) |
| `payload.admin.id` | ✅ | Datuak zerbitzatzen dituen administrazioa (`context.destinationAdmin.id`-ren berbera) |
| `payload.person.id` | ✅ | Datuak eskatzen diren pertsona (`context.subjectPerson.id`-ren berbera) |
| `payload.clientInstallment` | ✅ | Eskaera sortzen duen bezero-instalazioaren identifikatzailea |
| `payload.dataOriginInstanceId` | ❌ | Datu-iturburuaren instantziaren identifikatzailea |
| `payload.page` | ❌ | Orrikatzea: `firstItemPosition` lehen elementuaren posizioa da eta `numberOfItemsToBeReturned` zenbat elementu eskatzen diren. Erantzunak guztizkoa `itemsPagingContext`-en itzultzen du |
| `payload.coldStart` | ❌ | `true`, datu-mota horren berreskuratzea administrazioak bidalitako SRMD batek ez, coldstart SRMD erregistro batek eragiten duenean ([hasiera hotza](../../arquitectura/configuracion.md)). Ez badator edo `null` bada, ohiko eskaera da. Ikusi [erregistratu gabeko pertsona](#daturik-gabeko-erantzuna-http-200). 0.5.41 bertsiotik aurrera |

!!! info "Eremuen izenak"

    `context`-en eremuak `subjectPerson`, `dataType` eta `destinationAdmin` deitzen dira (**ez** `administration`). `payload`-en `person`, `dataType` eta `admin` deitzen dira. Endpoint-a inplementatzeko nahikoa da `context.subjectPerson.id` eta `context.dataType.id` irakurtzea (eta `context.destinationAdmin.id` administrazio bat baino gehiago zerbitzatzen badituzu).

---

## Erantzun arrakastatsua (HTTP 200)

> Erantzunaren egoera: `code` (`DN00InteropResponseStatus`), `errorId` eta `details`. Ikusi [Status](../semantica-base/modelo/status.md)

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

> **Erantzunaren egitura** (`DN00DataRetrieveResponseFromAdmin`): `code` erro-mailan doa, `context` eta `payload`-en ondoan. `payload`-en barruan:
>
> - `dataItems`: array bat, non **elementu bakoitzak negozio-objektua `data`-n biltzen duen** (`DN00DataRetrievedFromAdmin`). Aukerako `proposedScheduleItems` eremua izan dezake, administrazioak bezeroari erakusteko proposatzen dituen hitzorduekin.
> - `itemsPagingContext` (aukerakoa, orrikatzerako): `totalItemsCount` erabilgarri dauden elementuen guztizkoa da eta `startPosition` itzulitako lehen elementuaren posizioa. Biak osokoak dira.

## Daturik gabeko erantzuna (HTTP 200)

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

!!! note "Pertsona zure sisteman ez badago, erantzun berdina eman"

    `200` `dataItems: []`-rekin. Ez erantzun `404`: DENAk errore gisa hartzen du eta app/webak hutsegite bat jasoko du.

    - `coldStart: true` denean normala da: pertsona DENAn alta eman berri da, eta baliteke oraindik [Person-Sync Push](../person-sync/push.md) bidez zuregana iritsi ez izana.
    - `coldStart` gabe, eskaera zuk bidalitako SRMD batetik dator; beraz, DENAko pertsonak dagoeneko zure sisteman gordeta egon beharko luke. Erregistratu pertsonaren `oid`-a eta berrikusi zure log-etan pertsonen sinkronizazioa.

## Errore-erantzuna (HTTP 4xx/5xx)

Zure sistemak eskaera ezin duenean erantzun bakarrik (adibidez, datu-basea erabilgarri ez dagoenean):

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
  "details": { "details": "Ezin izan da datu-basera sartu" }
}
```

!!! warning "DENAk HTTP kodea bakarrik begiratzen du"

    `200` zuzena da; beste edozein kode (beste `2xx` batzuk barne) errorea da. DENAk ez ditu erroreen gorputza eta `code` eremua irakurtzen: `code: "CLIENT_ERR"` duen `200` bat zuzentzat hartzen da.

## Egoera-kodeak (`code`)

`code` informatiboa da. Bete ezazu itzultzen duzun HTTP kodearen arabera:

| Kodea | HTTP | Noiz |
|--------|:----:|--------|
| `OK` | `200` | Eskaera erantzunda, datuekin edo daturik gabe |
| `CLIENT_ERR` | `4xx` | Zure sistemak prozesatu ezin duen eskaera (adibidez, gaizki osatua) |
| `SERVER_ERR` | `5xx` | Zure sistemaren barne-errorea |

---

## Objektu-motak `dataItems[].data`-n

`dataItems` arrayaren elementu bakoitzak negozio-objektua bere `data` eremuan biltzen du. Objektu horrek [eremu komunak](./data/campos-comunes.md) (`oid`, `id`, `urls`, `originAdmin`, `aboutPerson`, `participatingOrgUnits`) heredatzen ditu eta eremu espezifikoak gehitzen ditu bere motaren arabera:

| `type` | Objektua | Dokumentazioa |
|--------|--------|---------------|
| `administrativeServiceProcedureRecord` | Espedientea | [expediente.md](./data/expediente.md) |
| `administrativeNotice` | Jakinarazpena | [notificacion.md](./data/notificacion.md) |
| `oneOffPayment` | Ordainketa bakarra | [pago.md](./data/pago.md) |
| `directDebitPayment` | Helbideratze bankarioa | [pago.md](./data/pago.md) |
| `scheduleItem` | Hitzordua | [cita.md](./data/cita.md) |
| `personData` | Pertsonaren datuak | [persona.md](./data/persona.md) |
| `personCredential` · `personCredentialForBasqueLanguageDegree` | Pertsonaren kredentzialak | [credencial-persona.md](./data/credencial-persona.md) |
| `economicBenefit` | Prestazio ekonomikoa | [beneficio-economico.md](./data/beneficio-economico.md) |
| `administrativeLedger` | Liburu erregistroa (Sarrerak/Irteerak) | [libro-registro.md](./data/libro-registro.md) |
| `administrativePersonRegister` · `administrativePersonRegisterForHousingPEV` · `administrativePersonRegisterForLastWill` · `administrativePersonRegisterForRevisionPEV` | Pertsona erregistroa | [registro-persona.md](./data/registro-persona.md) |
| `personEnrollment` · `personAcademicEnrollment` | Matrikula | [matricula.md](./data/matricula.md) |
| `personMedicalData` | Datu medikoak | [datos-medicos.md](./data/datos-medicos.md) |

Erreferentziatutako objektu lagungarriak:

| Objektua | Dokumentazioa |
|--------|---------------|
| Zerbitzua / Prozedura | [servicio-administrativo.md](./data/servicio-administrativo.md) |
| Unitate Organikoa | [unidad-organica.md](./data/unidad-organica.md) |
| Eremu komunak (oinarria) | [campos-comunes.md](./data/campos-comunes.md) |

---

## Adibidea — Jakinarazpena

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

## Adibidea — Ordainketa bakarra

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

## Adibidea — Liburu Erregistroa (Sarrerak/Irteerak)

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

## Adibidea — Hitzordua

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

## Adibidea — Helbideratze bankarioa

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

## Autentifikazioa

DENA konektoreak deia autentifikatzen du administrazioaren segurtasun-konfigurazioaren arabera:

| Mota | Konektoreak zer bidaltzen duen |
|------|--------------------------------|
| OAuth2 | `Authorization: Bearer <access_token>`. Tokena identitate-hornitzailearen (IdP) endpoint-ean lortzen da, konfiguratutako `clientId` eta sekretuarekin |
| Bearer | `Authorization: Bearer <token>`, konfiguratutako token finko batekin |
| Basic | `Authorization: Basic <kredentzialak>` |
| API key | Gakoa, konfiguratutako izena duen goiburuan |

Segurtasun-konfigurazioa ez badago, ez da autentifikazio-goiburuik bidaltzen.

---

## HTTP kodeak

| Kodea | Esanahia |
|--------|-------------|
| `200` | Datuak behar bezala itzuliak (zerrenda hutsa izan daiteke) |
| `400` | Eskaera gaizki osatua edo parametro baliogabeak |
| `401` | Baimenik gabe (token baliogabea edo iraungitua) |
| `403` | Debekatua (baimenik gabe) |
| `404` | Ez erabili. Daturik ez badago edo pertsona erregistratuta ez badago: `200` `dataItems: []`-rekin |
| `500` | Barne-errorea |
| `503` | Zerbitzua ez dago erabilgarri |

---

## Administrazioarentzako eskakizunak

1. `application/json` onartzen eta itzultzen duen `POST` endpoint bat eskaini DENAn konfiguratu duzun URLan (erreferentziazko oinarrizko konektoreak `/api/connector/retrieveData`-n argitaratzen du)
2. `context.subjectPerson.id` interpretatu pertsona identifikatzeko
3. `context.dataType.id` interpretatu datu-mota iragazteko
4. Objektuak eredu semantikoaren formatuan itzuli
5. Hizkuntza anitzeko testuak sartu (gaztelania eta euskara gutxienez)
6. Egoitza elektronikorako URLak sartu ahal denean
7. HTTP kode estandarrak errespetatu
8. `200` itzuli `dataItems: []`-rekin daturik ez badago edo pertsona zure sisteman ez badago (inoiz ez `404`)
9. 10 segundo baino gutxiagoan erantzun. DENAk 10 segundo itxaroten du saiakera bakoitzeko eta 30 guztira. Garaiz erantzuten ez baduzu edo `500`, `502`, `503` edo `504` itzultzen baduzu (baita `408`, `425` eta `429` ere), DENAk berriz saiatzen da (guztira 3 saiakera arte); beraz, eskaera bera behin baino gehiagotan iritsi daiteke. Gainerako erroreak ez dira berriz saiatzen
10. `code: "OK"` erabili `200`-rekin, `CLIENT_ERR` `4xx`-rekin eta `SERVER_ERR` `5xx`-rekin

---

## Lotutako dokumentazioa

| Dokumentua | Edukia |
|-----------|----------|
| [campos-comunes.md](./data/campos-comunes.md) | Objektu guztiek heredatzen dituzten eremuak (`oid`, `id`, `urls`, `originAdmin`, `aboutPerson`, `participatingOrgUnits`) |
| [expediente.md](./data/expediente.md) | Espediente administratiboa |
| [notificacion.md](./data/notificacion.md) | Jakinarazpena / komunikazioa |
| [libro-registro.md](./data/libro-registro.md) | Liburu erregistroa (Sarrerak/Irteerak) |
| [pago.md](./data/pago.md) | Ordainketa bakarra eta helbideratze bankarioa |
| [cita.md](./data/cita.md) | Aurretiko hitzordua / agenda-elementua |
| [servicio-administrativo.md](./data/servicio-administrativo.md) | Zerbitzua eta prozedura |
| [unidad-organica.md](./data/unidad-organica.md) | Unitate organikoa |
| [validaciones.md](./validaciones.md) | Formatu eta balioztapen arauak |
| [errores-troubleshooting.md](./errores-troubleshooting.md) | Errore arrunten gida |










<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
