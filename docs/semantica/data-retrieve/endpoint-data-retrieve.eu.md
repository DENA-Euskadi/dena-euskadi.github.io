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

| Eremua | Nahitaezkoa | Deskribapena |
|-------|:-----------:|-------------|
| `payload.dataType.id` | ✅ | Eskatutako datu-mota (`context.dataType.id`-ren berbera) |
| `payload.admin.id` | ✅ | Datuak zerbitzatzen dituen administrazioa (`context.destinationAdmin.id`-ren berbera) |
| `payload.person.id` | ✅ | Datuak eskatzen diren pertsona (`context.subjectPerson.id`-ren berbera) |
| `payload.clientInstallment` | ✅ | Eskaera sortzen duen bezero-instalazioaren identifikatzailea |
| `payload.dataOriginInstanceId` | ❌ | Datu-iturburuaren instantziaren identifikatzailea |
| `payload.page` | ❌ | Orrikatzea: `firstItemPosition` lehen elementuaren posizioa da eta `numberOfItemsToBeReturned` zenbat elementu eskatzen diren. Erantzunak guztizkoa `itemsPagingContext`-en itzultzen du |
| `payload.coldStart` | ❌ | `true`, pertsonarentzat datu-mota honen lehen berreskuratzean, inskripzioaren ondoren ([hasiera hotza](../../arquitectura/configuracion.md)). Ez badator edo `null` bada, ohiko eskaera da. 0.5.41 bertsiotik aurrera |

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

## Errore-erantzuna (HTTP 4xx/5xx)

```json
{
  "context": {
    "message": {
      "type": "CLIENT_RETRIEVE_RESP",
      "correlationId": "550e8400-e29b-41d4-a716-446655440000"
    }
  },
  "code": "CLIENT_ERR",
  "errorId": "PERSON_NOT_FOUND",
  "details": { "details": "Persona no encontrada en el sistema" }
}
```

!!! note "DENAk HTTP kodearen arabera erabakitzen du"

    DENAk errore gisa tratatzen du `200` ez den HTTP kodea duen edozein erantzun, eta ez du bere gorputza irakurtzen. Aurreko adibideko `errorId` eta `details` eremuak ez dira prozesatzen.

## Egoera-kodeak (`code`)

| Kodea | Deskribapena |
|--------|-------------|
| `OK` | Mezua behar bezala prozesatua |
| `CLIENT_ERR` | Bezeroaren errorea (eskaera gaizki osatua, pertsona ez da aurkitu) |
| `SERVER_ERR` | Zerbitzariaren errorea (barne-errorea) |
| `QUEUED` | Mezua ilaran prozesamendu asinkronorako |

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
| `404` | Pertsona ez da aurkitu. DENAk errore gisa tratatzen du, ez datu-gabezia gisa |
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
8. HTTP 200 itzuli `dataItems: []`-rekin daturik ez dagoenean (ez erabili 404)
9. 10 segundo baino gutxiagoan erantzun. DENAk 10 segundo itxaroten du saiakera bakoitzeko eta 30 guztira, eta eskaera berriz saia dezake (3 saiakera arte), beraz eskaera bera behin baino gehiagotan iritsi daiteke
10. `code: "OK"` erabili erantzun arrakastatsuetan eta `code: "CLIENT_ERR"` edo `code: "SERVER_ERR"` erroreetan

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
