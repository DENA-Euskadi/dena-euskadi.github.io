# :material-database-arrow-right: DATA-RETRIEVE

> **Bertsioa:** `v{{ dena.version }}` · **Data:** {{ dena.date }}

## Zer da?

**Data-Retrieve** DENAk administrazio publiko bakoitzari herritar baten datuak eskatzeko erabiltzen duen mekanismoa da. Administrazioak REST endpoint bat eskaintzen du eta datu-objektuak JSON formatu normalizatuan itzultzen ditu.

---

## Testuinguru-diagrama

![Testuinguru-diagrama](images/diagrama-contexto.png)

---

## Eredu Kontzeptuala

![Eredu Kontzeptuala](images/diagrama-modelo-datos.png)

---

## Datu-eredua

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#FFFFFF"
    primaryTextColor: "#1a4d1f"
    primaryBorderColor: "#70d680"
    lineColor: "#1a4d1f"
    fontSize: "13px"
    fontFamily: "Manrope, sans-serif"
    edgeLabelBackground: "#FFFFFF"
---
flowchart LR
    IFACE["Data Exchanged Object\n(interfazea)"]
    BASE["Data Exchanged Object BASE\nJatorriko Adm. erref. · Person erref. · Urls"]

    IFACE -.-> BASE

    RECORD["Record\n(espedientea)"]
    NOTICE["Administrative Notice\n(jakinarazpena)"]
    REGISTRY["Administrative Ledger\n(erregistro liburua)"]
    PAYBASE["Payment BASE"]
    SCHEDULE["Schedule\n(egutegia)"]

    BASE -.-> RECORD
    BASE -.-> NOTICE
    BASE -.-> REGISTRY
    BASE -.-> PAYBASE
    BASE -.-> SCHEDULE

    ONEOFF["OneOffPayment\n(likidazioak)"]
    DIRECTDEBIT["DirectDebitPayment\n(helbideratzeak)"]

    PAYBASE --> ONEOFF
    PAYBASE --> DIRECTDEBIT

    SRVBASE["Administrative Service Object BASE\nname · urls · org"]
    SRV["Zerbitzua\nJatorri-erref. · DENA erref. · SIA erref."]
    PROC["Prozedura\nJatorri-erref. · DENA erref. · SIA erref."]

    SRVBASE --> SRV
    SRVBASE --> PROC

    RECORD --> SRV
    RECORD --> PROC
    NOTICE --> PROC
    REGISTRY --> PROC
    PAYBASE --> PROC

    click RECORD "./data/expediente/" "Ver documentación de Expediente"
    click NOTICE "./data/notificacion/" "Ver documentación de Notificación"
    click REGISTRY "./data/libro-registro/" "Ikusi Erregistro Liburuaren dokumentazioa"
    click PAYBASE "./data/pago/" "Ver documentación de Pagos"
    click ONEOFF "./data/pago/" "Ver documentación de Pago Único"
    click DIRECTDEBIT "./data/pago/" "Ver documentación de Domiciliación"
    click SCHEDULE "./data/cita/" "Ver documentación de Cita"
    click SRV "./data/servicio-administrativo/" "Ver documentación de Servicio"
    click PROC "./data/servicio-administrativo/" "Ver documentación de Procedimiento"
    click BASE "./data/campos-comunes/" "Ver campos comunes heredados"

    style IFACE fill:#e3f2fd,stroke:#1565c0,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style BASE fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:3px,rx:10,ry:10
    style RECORD fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style NOTICE fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style REGISTRY fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style PAYBASE fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style SCHEDULE fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style ONEOFF fill:#ffcccc,stroke:#d8704a,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style DIRECTDEBIT fill:#e1d5e7,stroke:#9673a6,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style SRVBASE fill:#f0f0f0,stroke:#7a8477,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style SRV fill:#f0f0f0,stroke:#7a8477,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
    style PROC fill:#f0f0f0,stroke:#7a8477,color:#1a4d1f,stroke-width:2px,rx:10,ry:10
```

| Kolorea | Esanahia |
|-------|-------------|
| 🔵 Urdin argia | Oinarrizko interfazea (kontratua) |
| 🟣 Bioleta | Oinarrizko klase abstraktua |
| 🟠 Laranja | Trukatutako domeinu-objektuak |
| 🔴 Gorri argia | Ordainketa bakarra (OneOffPayment) |
| ⚪ Gris argia | Testuinguru hierarkikoa (Zerbitzua / Prozedura) |

| Lerroa | Esanahia |
|-------|-------------|
| Etena | Herentzia ("hedatzen du") |
| Jarraitua | Konposizioa / erreferentzia |

---

## Dokumentazioa

!!! tip "Hasi hemen"

    [:octicons-arrow-right-24: **Urratsez urratseko inplementazio-gida**](./guia-implementacion.md) — Zure administrazioan endpointa inplementatzeko behar duzun guztia.

### Endpoint

| Dokumentua | Edukia |
|---|---|
| [:octicons-arrow-right-24: Endpoint](./endpoint-data-retrieve.md) | REST kontratua: request, response, JSON adibideak eta HTTP kodeak |

### Datu-objektuak

??? note "Ikusi datu-objektu guztiak"

    | Objektua | Deskribapena | Dokumentua |
    |---|---|---|
    | **:material-folder-open: Espedientea** | Izapidetzen ari den administrazio-espedientea | [expediente.md](./data/expediente.md) |
    | **:material-email-open: Jakinarazpena** | Jakinarazpen ofiziala edo komunikazioa | [notificacion.md](./data/notificacion.md) |
    | **:material-credit-card: Ordainketa** | Ordainketa bakarra edo banku-helbideratzea | [pago.md](./data/pago.md) |
    | **:material-calendar-clock: Hitzordua** | Aurretiazko hitzordua edo agenda-elementua | [cita.md](./data/cita.md) |
    | **:material-account-circle: Pertsona** | Herritarraren datuak | [persona.md](./data/persona.md) |
    | **:material-card-account-details: Pertsonaren kredentziala** | Txartelak, tituluak eta hizkuntza-profilak | [credencial-persona.md](./data/credencial-persona.md) |
    | **:material-cash: Onura ekonomikoa** | Laguntzak eta diru-laguntzak | [beneficio-economico.md](./data/beneficio-economico.md) |
    | **:material-book-open-page-variant: Erregistro Liburua** | Sarrera/irteera erregistro-idazpena | [libro-registro.md](./data/libro-registro.md) |
    | **:material-account-box-multiple: Pertsonaren erregistroa** | Pertsonaren erregistroa (PEB, azken nahia…) | [registro-persona.md](./data/registro-persona.md) |
    | **:material-school: Matrikula** | Matrikulak eta matrikula akademikoak | [matricula.md](./data/matricula.md) |
    | **:material-medical-bag: Datu medikoak** | Datu medikoak (DBEO kategoria berezia) | [datos-medicos.md](./data/datos-medicos.md) |
    | **:material-cog: Administrazio Zerbitzua** | Zerbitzua eta prozedura | [servicio-administrativo.md](./data/servicio-administrativo.md) |
    | **:material-office-building: Unitate Organikoa** | Parte hartzen duen unitate antolatzailea | [unidad-organica.md](./data/unidad-organica.md) |
    | **:material-book-off: Erregistro Ofiziala** *(zaharkitua)* | ⚠️ Erregistro Liburuak ordezkatua | [registro-oficial.md](./data/registro-oficial.md) |

### Gida osagarriak

| Dokumentua | Edukia |
|---|---|
| [:material-database-outline: Eremu komunak](./data/campos-comunes.md) | Objektu guztiek heredatutako eremuak (OID, ID, URLak, erref.) |
| [Balidazioak](./validaciones.md) | Balidazio-arauak, formatuak eta murrizketak |
| [Erroreak eta troubleshooting](./errores-troubleshooting.md) | Ohiko erroreen eta konponbidearen gida |
| [Kode-snippetak](./snippets-codigo.md) | Java, C#, Python, Node.js eta PHP inplementazioa |

---

## Fluxuaren laburpena

1. DENAk `POST /api/retrieveData` bidaltzen du pertsonaren identifikatzailearekin eta datu motarekin
2. Administrazioak pertsona identifikatzen du (`context.subjectPerson`)
3. Administrazioak datu motaren arabera iragazten du (`context.dataType`)
4. Administrazioak objektuak `payload.dataItems[]` barruan itzultzen ditu

### Datu motak (`dataType.id`)

`dataType`-ren `id` objektu bakoitzaren marshallTypeId-ari dagokio (`DN00DataTypeEnum` enum-a):

| `dataType.id` | Espero diren datuak |
|--------------|-----------------|
| `ADMINISTRATIVE_RECORD` | Espedienteak |
| `ADMINISTRATIVE_NOTICE` | Jakinarazpenak |
| `PAYMENT_ONE_OFF_PAYMENT` / `PAYMENT_DIRECT_DEBIT_PAYMENT` | Ordainketak |
| `SCHEDULE` | Hitzorduak |
| `PERSON_DATA` | Pertsonaren datuak |
| `PERSON_CREDENTIAL` / `PERSON_CREDENTIAL_FOR_BASQUE_LANGUAGE_DEGREE` | Pertsonaren kredentzialak |
| `ECONOMIC_BENEFIT` | Onura ekonomikoak |
| `ADMINISTRATIVE_LEDGER` | Erregistro liburua |
| `ADMINISTRATIVE_PERSON_REGISTER` (+ `…FOR_HOUSING_PEV` / `…FOR_LAST_WILL` / `…FOR_REVISION_PEV`) | Pertsonaren erregistroa |
| `PERSON_ENROLLMENT` / `PERSON_ACADEMIC_ENROLLMENT` | Matrikulak |
| `PERSON_MEDICAL_DATA` | Datu medikoak |

> **Oharra:** Zerrenda osoa (`DN00DataTypeEnum` enum-aren 17 motak) hemen dago: [DataTypeRef](../semantica-base/modelo/data-type-ref.md). `ADMINISTRATIVE_OFFICIAL_REGISTER_RECORD` mota **zaharkituta** dago; erabili `ADMINISTRATIVE_LEDGER`.

---

## Request-aren egitura

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#FFFFFF"
    primaryTextColor: "#1a4d1f"
    primaryBorderColor: "#70d680"
    lineColor: "#1a4d1f"
    fontSize: "12px"
    fontFamily: "Manrope, sans-serif"
---
flowchart LR
    ROOT["InteropMessage"] --> CTX["context"]
    ROOT --> PAYLOAD["payload"]

    CTX --> MSG["message"]
    CTX --> ORIGIN["originAdmin"]
    CTX --> DEST["destinationAdmin"]
    CTX --> PERSON["subjectPerson"]
    CTX --> DTYPE["dataType"]

    MSG --> MTYPE["type"]
    MSG --> CORR["correlationId"]
    MSG --> ROUTE["interopRouteData"]

    PAYLOAD --> PDTYPE["dataType"]
    PAYLOAD --> PADMIN["admin"]
    PAYLOAD --> PPERSON["person"]
    PAYLOAD --> PCLIENT["clientInstallment"]
    PAYLOAD --> PORIGIN["dataOriginInstanceId"]
    PAYLOAD --> PPAGE["page"]
    PAYLOAD --> PCOLD["coldStart"]

    style ROOT fill:#70d680,stroke:#1a4d1f,color:#1a4d1f,stroke-width:3px,rx:8,ry:8
    style CTX fill:#e3f2fd,stroke:#1565c0,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PAYLOAD fill:#e3f2fd,stroke:#1565c0,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style ORIGIN fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PCLIENT fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PORIGIN fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PPAGE fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PCOLD fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style MSG fill:#e1d5e7,stroke:#9673a6,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style MTYPE fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style CORR fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style ROUTE fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style DEST fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PERSON fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style DTYPE fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PDTYPE fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PADMIN fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PPERSON fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
```

```json
{
    "context": {
        "message": {
            "type": "CLIENT_RETRIEVE_REQ",
            "correlationId": "541ECEAE-228B-4588-9504-44D9094322B5",
            "interopRouteData": [
                {
                    "denaComponentId": "DENA_ADMIN_CONNECTOR",
                    "timestamp": "2026-11-09T20:37:55.847000900Z"
                }
            ]
        },
        "originAdmin": {
            "id": "dena_connector"
        },
        "destinationAdmin": {
            "id": "SANDBOXCIF",
            "oid": "6d9d73d4-3d3d-6d3d-ad3d-3d3d3d3d3011"
        },
        "subjectPerson": {
            "id": "11189396B",
            "oid": "631011F3-9A2F-4D08-9F56-B7F4D6A0749E"
        },
        "dataType": {
            "id": "SCHEDULE",
            "oid": "7e0e84e5-4e4e-7e4e-be4e-4e4e4e4e4006"
        }
    },
    "payload": {
        "dataType": {
            "id": "SCHEDULE",
            "oid": "7e0e84e5-4e4e-7e4e-be4e-4e4e4e4e4006"
        },
        "admin": {
            "id": "SANDBOXCIF",
            "oid": "6d9d73d4-3d3d-6d3d-ad3d-3d3d3d3d3011"
        },
        "person": {
            "id": "11189396B",
            "oid": "631011F3-9A2F-4D08-9F56-B7F4D6A0749E"
        },
        "clientInstallment": "ED4576E0-DF47-4D2F-B039-A91228B3F09E",
        "dataOriginInstanceId": "DEFAULT",
        "page": {
            "firstItemPosition": 0,
            "numberOfItemsToBeReturned": 50
        },
        "coldStart": true
    }
}
```

| Eremua | Nahitaezkoa | Deskribapena |
|-------|:-----------:|-------------|
| `context.message.type` | ✅ | Mezu mota. Ikusi [`DN00InteropMessageType`]({{ repos.common_api_blob }}/denaCommonAPIModelClasses/src/main/java/dena/api/common/interop/context/DN00InteropMessageType.java) |
| `context.message.correlationId` | ✅ | Trazabilitaterako korrelazio UUIDa. Ikusi [`DN00InteropMessageData`]({{ repos.common_api_blob }}/denaCommonAPIModelClasses/src/main/java/dena/api/common/interop/context/DN00InteropMessageData.java) |
| `context.message.interopRouteData` | ❌ | Osagaien traza. Ikusi [`DN00IteropRouteDataItem`]({{ repos.common_api_blob }}/denaCommonAPIModelClasses/src/main/java/dena/api/common/interop/context/DN00IteropRouteDataItem.java) |
| `context.dataType` | ✅ | Eskatutako datu mota. Ikusi [`DN00DataTypeEnum`]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DataTypeEnum.java) |
| `context.originAdmin` | ❌ | Eskaeraren jatorria: DENA konektorea (`id`-aren balioa `dena_connector`). Ikusi [`DN00InteropContext`]({{ repos.common_api_blob }}/denaCommonAPIModelClasses/src/main/java/dena/api/common/interop/context/DN00InteropContext.java) |
| `context.destinationAdmin` | ✅ | Helmugako administrazioa. Ikusi [`DN00InteropContext`]({{ repos.common_api_blob }}/denaCommonAPIModelClasses/src/main/java/dena/api/common/interop/context/DN00InteropContext.java) |
| `context.subjectPerson` | ✅ | Datuak eskatzen zaizkion pertsona. Ikusi [`DN00InteropContext`]({{ repos.common_api_blob }}/denaCommonAPIModelClasses/src/main/java/dena/api/common/interop/context/DN00InteropContext.java) |
| `payload.dataType` | ✅ | Eskatutako datu mota (`context.dataType`-ren errepika). Ikusi [`DN00DataTypeEnum`]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DataTypeEnum.java) |
| `payload.admin` | ✅ | Datuak zerbitzatzen dituen administrazioa (`context.destinationAdmin`-ren errepika) |
| `payload.person` | ✅ | Datuak eskatzen zaizkion pertsona (`context.subjectPerson`-ren errepika) |
| `payload.clientInstallment` | ✅ | Eskaera sortzen duen bezero-instalazioaren identifikatzailea |
| `payload.dataOriginInstanceId` | ❌ | Datu-iturburuaren instantziaren identifikatzailea |
| `payload.page` | ❌ | Orrikatzea: `firstItemPosition` lehen elementuaren posizioa da eta `numberOfItemsToBeReturned` zenbat elementu eskatzen diren |
| `payload.coldStart` | ❌ | `true`, datu-mota horren berreskuratzea administrazioak bidalitako SRMD batek ez, coldstart SRMD erregistro batek eragiten duenean ([hasiera hotza](../../arquitectura/configuracion.md)). 0.5.41 bertsiotik aurrera |

### Mezu motak (`message.type`)

| Balioa | Deskribapena |
|-------|-------------|
| `CLIENT_RETRIEVE_REQ` | Datuen berreskuratze eskaera — zure endpointak jasotzen duen mota |
| `CLIENT_RETRIEVE_RESP` | Eskatutako datuekin itzultzen duzun erantzuna |

Ikusi balioen zerrenda osoa hemen: [Mezu Motak](../semantica-base/modelo/message-types.md).

### Ibilbidearen traza (`interopRouteData`)

Mezua DENAren osagai batetik pasatzen den bakoitzean, traza-sarrera bat gehitzen da:

| Eremua | Mota | Deskribapena |
|-------|------|-------------|
| `denaComponentId` | `DN00InteropComponent` | Osagaiaren identifikatzailea (`CLIENT_INSTALLMENT`, `DENA_CORE`, `DENA_ADMIN_CONNECTOR`, `ADMIN`) |
| `timestamp` | `String` (ISO 8601) | Osagaiak mezua prozesatu zuen unea |

---

## Response-aren egitura

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#FFFFFF"
    primaryTextColor: "#1a4d1f"
    primaryBorderColor: "#70d680"
    lineColor: "#1a4d1f"
    fontSize: "12px"
    fontFamily: "Manrope, sans-serif"
---
flowchart LR
    ROOT["InteropResponse"] --> CTX["context"]
    ROOT --> PAYLOAD["payload"]
    ROOT --> CODE["code"]
    ROOT --> ERRID["errorId"]
    ROOT --> DETAILS["details"]

    CTX --> PERSON["subjectPerson"]
    CTX --> DTYPE["dataType"]
    CTX --> DEST["destinationAdmin"]

    PAYLOAD --> ITEMS["dataItems"]
    ITEMS --> RECORD["Espedientea"]
    ITEMS --> NOTICE["Jakinarazpena"]
    ITEMS --> REGISTRY["Erregistro Liburua"]
    ITEMS --> PAYMENT["Ordainketa"]
    ITEMS --> SCHEDULE["Hitzordua"]

    click RECORD "./data/expediente/" "Ver documentación de Expediente"
    click NOTICE "./data/notificacion/" "Ver documentación de Notificación"
    click REGISTRY "./data/libro-registro/" "Ikusi Erregistro Liburuaren dokumentazioa"
    click PAYMENT "./data/pago/" "Ver documentación de Pagos"
    click SCHEDULE "./data/cita/" "Ver documentación de Cita"

    style ROOT fill:#70d680,stroke:#1a4d1f,color:#1a4d1f,stroke-width:3px,rx:8,ry:8
    style CTX fill:#e3f2fd,stroke:#1565c0,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PAYLOAD fill:#e3f2fd,stroke:#1565c0,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style CODE fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style ERRID fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style DETAILS fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PERSON fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style DTYPE fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style DEST fill:#e8f5e8,stroke:#2e7d32,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style ITEMS fill:#f5d836,stroke:#1a4d1f,color:#1a4d1f,stroke-width:3px,rx:8,ry:8
    style RECORD fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style NOTICE fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style REGISTRY fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style PAYMENT fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
    style SCHEDULE fill:#ffe6cc,stroke:#d79b00,color:#1a4d1f,stroke-width:2px,rx:8,ry:8
```

```json
{
    "context": {
        "message": {
            "type": "CLIENT_RETRIEVE_RESP",
            "correlationId": "541ECEAE-228B-4588-9504-44D9094322B5",
            "interopRouteData": [
                {
                    "denaComponentId": "DENA_ADMIN_CONNECTOR",
                    "timestamp": "2026-11-09T20:37:55.8470009Z"
                },
                {
                    "denaComponentId": "ADMIN",
                    "timestamp": "2026-11-10T08:17:46.029Z"
                }
            ]
        },
        "destinationAdmin": {
            "id": "SANDBOXCIF",
            "oid": "6d9d73d4-3d3d-6d3d-ad3d-3d3d3d3d3011"
        },
        "subjectPerson": {
            "id": "11189396B",
            "oid": "631011F3-9A2F-4D08-9F56-B7F4D6A0749E"
        },
        "dataType": {
            "id": "SCHEDULE",
            "oid": "7e0e84e5-4e4e-7e4e-be4e-4e4e4e4e4006"
        }
    },
    "code": "OK",
    "payload": {
        "dataItems": [
            {
                "data": {
                    "type": "scheduleItem",
                    "dayOfMonth": "20",

                    "durationMinutes": 30,
                    "hourOfDay": "10",
                    "id": "SANDBOX-SCHED-1794256626566",
                    "lastChangedAt": "2026-11-09T20:37:06.5668985Z",
                    "minuteOfHour": "0",
                    "monthOfYear": "9",
                    "oid": "D8815353-5B1D-47DE-9B65-57ABB58CEDAB",
                    "priority": "MEDIUM",
                    "subject": {
                        "SPANISH": "Título de familia numerosa",
                        "BASQUE": "Título de familia numerosa"
                    },
                    "urls": [
                        {
                            "id": "48D2",
                            "tags": [
                                "default"
                            ],
                            "value": "https://sandbox.dena.eus/schedules"
                        }
                    ],
                    "year": "2040"
                }
            },
            {
                "data": {
                    "type": "scheduleItem",
                    "dayOfMonth": "22",

                    "durationMinutes": 30,
                    "hourOfDay": "10",
                    "id": "SANDBOX-SCHED-1794256564175",
                    "lastChangedAt": "2026-11-09T20:36:04.1756730Z",
                    "minuteOfHour": "0",
                    "monthOfYear": "12",
                    "oid": "A03F751D-E58B-4767-A0A6-35A7859B3EAA",
                    "priority": "MEDIUM",
                    "subject": {
                        "SPANISH": "Caducidad BakQ",
                        "BASQUE": "Caducidad BakQ"
                    },
                    "urls": [
                        {
                            "id": "AA46",
                            "tags": [
                                "default"
                            ],
                            "value": "https://sandbox.dena.eus/schedules"
                        }
                    ],
                    "year": "2026"
                }
            },
            {
                "data": {
                    "type": "scheduleItem",
                    "dayOfMonth": "12",

                    "durationMinutes": 30,
                    "hourOfDay": "10",
                    "id": "SANDBOX-SCHED-1794256666986",
                    "lastChangedAt": "2026-11-09T20:37:46.9870283Z",
                    "minuteOfHour": "0",
                    "monthOfYear": "11",
                    "oid": "31FB5F96-0F9E-491C-B70A-A126F056C12B",
                    "priority": "MEDIUM",
                    "subject": {
                        "SPANISH": "Cita Osakidetza",
                        "BASQUE": "Cita Osakidetza"
                    },
                    "urls": [
                        {
                            "id": "A754",
                            "tags": [
                                "default"
                            ],
                            "value": "https://sandbox.dena.eus/schedules"
                        }
                    ],
                    "year": "2026"
                }
            }
        ]
    }
}
```

| Eremua | Deskribapena |
|-------|-------------|
| `context` | Jasotako testuinguruaren oihartzuna (mezu motak erantzuna adierazten du) |
| `payload.dataItems` | Datu-objektuen array-a; bakoitza `"data"` eremu batean bilduta |
| `code` | Erantzunaren egoera (`DN00InteropResponseStatus`). Informatiboa, ikusi [Egoera-kodeak](#egoera-kodeak-code) |
| `errorId` | Errore-kodea (aukerakoa, erroreetan soilik) |
| `details` | Errorearen mezu deskribatzailea (aukerakoa) |

> **Garrantzitsua:** `dataItems`-eko elementu bakoitzak datu-objektua `"data"` eremu batean bilduta du. `data.type` eremuak objektu motaren izena ematen du (adib. `scheduleItem`). Egitura osoa ikusteko, kontsultatu datu-mota bakoitzaren dokumentazioa.

### Egoera-kodeak (`code`)

`code` informatiboa da. Bete ezazu itzultzen duzun HTTP kodearen arabera:

| Kodea | HTTP | Noiz |
|--------|:----:|--------|
| `OK` | `200` | Eskaera erantzunda, datuekin edo daturik gabe |
| `CLIENT_ERR` | `4xx` | Zure sistemak prozesatu ezin duen eskaera (adibidez, gaizki osatua) |
| `SERVER_ERR` | `5xx` | Zure sistemaren barne-errorea |

### HTTP kodeak

| Kodea | Esanahia |
|--------|-------------|
| `200` | Datuak behar bezala itzulita (zerrenda hutsa izan daiteke) |
| `400` | Eskaera gaizki osatua edo parametro baliogabeak |
| `401` | Baimenik gabe (token baliogabea edo iraungitua) |
| `403` | Debekatua (baimenik gabe) |
| `404` | Ez erabili. Daturik ez badago edo pertsona erregistratuta ez badago: `200` `dataItems: []`-rekin |
| `500` | Barne-errorea |
| `503` | Zerbitzua ez dago erabilgarri |

!!! warning "DENAk HTTP kodea bakarrik begiratzen du"

    `200` zuzena da; beste edozein kode (beste `2xx` batzuk barne) errorea da. DENAk ez ditu erroreen gorputza eta `code` eremua irakurtzen. Daturik ez badago edo pertsona zure sisteman ez badago, erantzun `200` `dataItems: []`-rekin ([xehetasunak](./endpoint-data-retrieve.md#daturik-gabeko-erantzuna-http-200)).

---

## Glosarioa

| Terminoa | Deskribapena |
|---------|-------------|
| OID | Identifikatzaile tekniko bakarra (sistemak esleitua) |
| ID | Negozio-identifikatzailea (irakurgarria, administrazioak esleitua) |
| DIR3 | AGEko Unitate Organikoen eta Bulegoen Direktorio Komuna |
| SIA | Administrazio Informazio Sistema (AGEren zerbitzu-katalogoa) |
| LanguageTexts | Hizkuntza anitzeko objektua, `SPANISH`, `BASQUE`, `ENGLISH` gakoekin |
| dataItems | Administrazioak itzultzen dituen domeinu-objektuen array-a |
| interopRouteData | Mezua igaro den DENAren osagaien traza. Ikusi [`DN00IteropRouteDataItem`]({{ repos.common_api_blob }}/denaCommonAPIModelClasses/src/main/java/dena/api/common/interop/context/DN00IteropRouteDataItem.java) |
| correlationId | Request eta response korrelazionatzeko aukera ematen duen UUIDa. Ikusi [`DN00InteropMessageData`]({{ repos.common_api_blob }}/denaCommonAPIModelClasses/src/main/java/dena/api/common/interop/context/DN00InteropMessageData.java) |










<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
