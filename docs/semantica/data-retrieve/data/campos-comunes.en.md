# :material-database-outline: Common Fields (Base Fields)

> - **Version:** `v{{ dena.version }}`
> - **Date:** {{ dena.date }}
> - **Code:** [DN00DENADataExchangedObjectBase.java]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DENADataExchangedObjectBase.java)

## Description

All data objects exchanged in DATA-RETRIEVE inherit a set of common fields from the base class `DN00DENADataExchangedObjectBase`. This document describes those fields.

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#FFFFFF"
    primaryTextColor: "#000000"
    primaryBorderColor: "#CCCCCC"
    lineColor: "#4A4A4A"
    fontSize: "12px"
---
flowchart LR
    BASE["<b>DN00DENADataExchangedObjectBase</b><br/><i>Base class of all objects</i>"]

    BASE --> OID["oid<br/><i>Unique technical identifier</i>"]
    BASE --> ID["id<br/><i>Business identifier</i>"]
    BASE --> URLS["urls[]<br/><i>value · lang · tags</i>"]
    BASE --> CHANGED["lastChangedAt<br/><i>last change at origin</i>"]
    BASE --> ADMIN["originAdmin<br/><i>oid · id · dir3Id</i>"]
    BASE --> PERSON["aboutPerson<br/><i>oid · id</i>"]
    BASE --> ORGUNITS["participatingOrgUnits[]<br/><i>orgUnit · role</i>"]

    style BASE fill:#e1d5e7,stroke:#9673a6,color:#000000,rx:8,ry:8
    style OID fill:#dae8fc,stroke:#6c8ebf,color:#000000,rx:6,ry:6
    style ID fill:#dae8fc,stroke:#6c8ebf,color:#000000,rx:6,ry:6
    style URLS fill:#d5e8d4,stroke:#82b366,color:#000000,rx:6,ry:6
    style CHANGED fill:#dae8fc,stroke:#6c8ebf,color:#000000,rx:6,ry:6
    style ADMIN fill:#fff2cc,stroke:#d6b656,color:#000000,rx:6,ry:6
    style PERSON fill:#fff2cc,stroke:#d6b656,color:#000000,rx:6,ry:6
    style ORGUNITS fill:#efe0d3,stroke:#a1887f,color:#000000,rx:6,ry:6
```

| Colour | Meaning |
|--------|---------|
| 🟣 Violet | Abstract base class |
| 🔵 Light blue | Mandatory fields (oid, id) |
| 🟢 Green | Access URLs |
| 🟡 Yellow | Optional fields (refs auto-completed by DENA) |
| 🟤 Brown | List of participating organisational units (optional) |

---

## Fields inherited by all objects

| Field | Type | Mandatory | Description |
|-------|------|:---------:|-------------|
| `oid` | `OID` | ✅ | Unique technical identifier assigned by the administration's system |
| `id` | `ID` | ✅ | Human-readable business identifier (assigned by the administration) |
| `urls` | `Array` | ❌ | Access URLs to the object in the e-government portal |
| `lastChangedAt` | `Instant` | ✅ | Last change of the data at the origin. **Very important**: DENA-CORE uses it to compute the NEW/UPDATED/UNCHANGED state in the UI |
| `originAdmin` | `OrgAdminRef` | ❌ | Reference to the originating administration. If not provided, DENA completes it automatically |
| `aboutPerson` | `PersonRef` | ❌ | Reference to the person the object is about. If not provided, DENA completes it automatically |
| `participatingOrgUnits` | `Array` | ❌ | Organisational units of the administration involved in the data, each with its role. See [detail](#detail-of-participatingorgunits) |

---

## Detail of `lastChangedAt`

Instant (ISO 8601 format) of the last change of the data **in the administration's origin system**. It is a key field: DENA-CORE compares it with the last time that type of data was retrieved from the administration to decide the NEW/UPDATED/UNCHANGED state shown in the UI. If `lastChangedAt` is more recent than the last retrieval, the data is marked as NEW/UPDATED.

!!! warning "Always fill in `lastChangedAt` on every object you return"

    This field is **very important** for the person's experience in DENA-APP: it is what lets the UI mark a piece of data as **new or updated**. If your *data provider* does not set `lastChangedAt` (or leaves it fixed), DENA cannot tell which data is new and the person will not see the "new/updated" indicators correctly.

    It usually comes from the same column you use to detect changes in [Metadata-Sync](../../metadata-sync/index.md): `COALESCE(LAST_UPDATED_AT, CREATED_AT)`.

```json
{
  "lastChangedAt": "2026-08-19T08:07:56.742Z"
}
```

---

## Detail of `originAdmin`

Identifies the **administration the data belongs to**. It is an [OrgAdminRef](../../semantica-base/modelo/org-admin-ref.md) and must be registered in DENA. To indicate a department of that administration, use [`participatingOrgUnits`](#detail-of-participatingorgunits).

**One** of these fields is enough. DENA obtains the rest from its directory:

| Field | Description |
|-------|-------------|
| `id` | Identifier of the administration (for example, its NIF) |
| `dir3Id` | DIR3 code |
| `oid` | DENA internal identifier |

```json
{
  "originAdmin": { "id": "S4833001C" }
}
```

It is optional. Send it when the data **does not belong to the administration that responds**, for example if a single system serves data for several administrations.

!!! info "Filled in automatically (since version 0.5.41)"
    If `originAdmin` is not sent or arrives empty, DENA completes it with the administration of the original request. The same applies to [`aboutPerson`](#detail-of-aboutperson). DENA only completes these fields when they are not provided.

---

## Detail of `aboutPerson`

Identifies the person the data refers to. It is a [PersonRef](../../semantica-base/modelo/person-ref.md). It is optional because DENA fills it in with the person from the request context.

```json
{
  "aboutPerson": {
    "oid": "DAA35E71-5B28-44BF-9DAE-A412E1CEC538",
    "id": "12345678A"
  }
}
```

---

## Detail of `urls`

Array of URLs that provide access to the object in the e-government portal. Each element has the following structure:

```json
{
  "urls": [
    {
      "id": "main-es",
      "value": "https://sede.miadmin.eus/expediente/EXP-2024-00123",
      "lang": "SPANISH",
      "tags": ["default"]
    },
    {
      "id": "main-eu",
      "value": "https://egoitza.miadmin.eus/espedientea/EXP-2024-00123",
      "lang": "BASQUE",
      "tags": ["default"]
    }
  ]
}
```

| Field | Type | Mandatory | Description |
|-------|------|:---------:|-------------|
| `value` | `String` | ✅ | Full URL (HTTPS) |
| `lang` | `String` | ❌ | Language of the URL: `SPANISH`, `BASQUE`, `ENGLISH` |
| `tags` | `Array<String>` | ❌ | Tags to classify the URL |

### Common tags

| Tag | Use |
|-----|-----|
| `default` | Main access URL to the object |
| `payment` | Payment URL (in payment-type objects) |
| `payment-receipt` | Payment receipt URL |

---

## Detail of `participatingOrgUnits`

List of the **organisational units** of the administration (departments, areas, services…) involved in the data, each with its **role**. It is optional and any data type can carry it. Unlike `originAdmin`, which identifies the administration, this field indicates which units of that administration are involved.

It is used to show who manages, resolves or handles enquiries about a piece of data when several units are involved. Order matters: if DENA needs a single unit and no specific role is requested, it takes the **first** one in the list, so send the main one first. If several units have the same role, the first one with that role is used. If you only know one unit, send only that one, and use `OTHER` if no role fits.

Each element always carries these two fields:

| Field | Type | Description |
|-------|------|-------------|
| `orgUnit` | `Object` | The organisational unit: identifiers (`oid`, `id`, `dir3Id`), name by language and URLs. Its structure is described in [Organisational Unit](./unidad-organica.md) |
| `role` | `String` (enum) | The role that unit plays in the data |

### Roles (`role`)

| Code | Description |
|------|-------------|
| `RESPONSIBLE` | Responsible unit |
| `MANAGING` | Managing (processing) unit |
| `INFORMER` | Informing unit |
| `SOLVER` | Resolving unit |
| `OTHER` | Other role |

Example with two units:

```json
{
  "participatingOrgUnits": [
    {
      "orgUnit": {
        "oid": "ORG-OID-001",
        "id": "ORG-URBANISMO",
        "dir3Id": "EA0000001",
        "displayNameByLanguage": {
          "SPANISH": "Departamento de Urbanismo",
          "BASQUE": "Hirigintza Saila"
        }
      },
      "role": "MANAGING"
    },
    {
      "orgUnit": {
        "oid": "ORG-OID-002",
        "id": "ORG-MEDIO-AMBIENTE",
        "displayNameByLanguage": {
          "SPANISH": "Departamento de Medio Ambiente",
          "BASQUE": "Ingurumen Saila"
        }
      },
      "role": "INFORMER"
    }
  ]
}
```

The mandatory fields of `orgUnit` and the recommendations for filling it in are in [Organisational Unit](./unidad-organica.md).

---

## Full example with common fields

```json
{
  "type": "administrativeServiceProcedureRecord",
  "oid": "EXP-OID-001",
  "id": "EXP-2024-00123",
  "lastChangedAt": "2026-08-19T08:07:56.742Z",
  "originAdmin": {
    "oid": "6AE83A0C-2202-4666-9857-3334C14663A2",
    "id": "S4833001C",
    "dir3Id": "EA0000001"
  },
  "aboutPerson": {
    "oid": "DAA35E71-5B28-44BF-9DAE-A412E1CEC538",
    "id": "12345678A"
  },
  "participatingOrgUnits": [
    {
      "orgUnit": {
        "id": "ORG-URBANISMO",
        "displayNameByLanguage": { "SPANISH": "Departamento de Urbanismo", "BASQUE": "Hirigintza Saila" }
      },
      "role": "MANAGING"
    }
  ],
  "urls": [
    { "id": "main", "value": "https://sede.miadmin.eus/expediente/EXP-2024-00123", "lang": "SPANISH", "tags": ["default"] }
  ],
  "...": "object-specific fields"
}
```

---

## Notes for the administration

- The `originAdmin` and `aboutPerson` fields are **optional**. If the administration does not include them, DENA will complete them automatically from the request context.
- The `participatingOrgUnits` field is **optional**. If you send it, order matters: the first unit is the one taken by default. See [detail](#detail-of-participatingorgunits).
- It is recommended to include at least one URL with the `default` tag for each supported language (Spanish and Basque as a minimum).
- The `oid` field must be unique within the administration's system for that object type.
- The `id` field must be the business identifier that the person recognises (e.g. the record number visible in the portal).

---

## Objects that inherit these fields

| Type (`type`) | Object | Document |
|---------------|--------|----------|
| `administrativeServiceProcedureRecord` | Record | [expediente.md](./expediente.md) |
| `administrativeNotice` | Notification | [notificacion.md](./notificacion.md) |
| `oneOffPayment` | One-off payment | [pago.md](./pago.md) |
| `directDebitPayment` | Direct debit | [pago.md](./pago.md) |
| `scheduleItem` | Appointment | [cita.md](./cita.md) |
| `personData` | Person data | [persona.md](./persona.md) |
| `personCredential` | Person Credential | [credencial-persona.md](./credencial-persona.md) |
| `personCredentialForBasqueLanguageDegree` | Basque Language Accreditation | [credencial-persona.md](./credencial-persona.md) |
| `economicBenefit` | Economic Benefit | [beneficio-economico.md](./beneficio-economico.md) |
| `administrativeLedger` | Administrative Ledger (Entry/Exit) | [libro-registro.md](./libro-registro.md) |
| `administrativePersonRegister` | Person Register | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForHousingPEV` | Housing PEV Register | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForLastWill` | Last Will Register | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForRevisionPEV` | PEV Revision | [registro-persona.md](./registro-persona.md) |
| `personEnrollment` | Enrollment | [matricula.md](./matricula.md) |
| `personAcademicEnrollment` | Academic Enrollment | [matricula.md](./matricula.md) |
| `personMedicalData` | Medical Data | [datos-medicos.md](./datos-medicos.md) |

See also: [`DN00DataTypeEnum.java`]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DataTypeEnum.java) — enumeration with all available data types.




---

## 🔗 Source code

| Class | Repository |
|-------|------------|
| DN00DENADataExchangedObjectBase | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DENADataExchangedObjectBase.java) |
| DN00OrgUnitReference | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitReference.java) |
| DN00OrgUnitReferenceWithRole | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitReferenceWithRole.java) |
| DN00OrgUnitRole | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitRole.java) |


---

## 🧪 Tests and examples

> Repository: [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

| Mock Factory | Repository |
|--------------|------------|
| DN99DENATestMockObjFactoryForStateWithDescriptionBase | [View code]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/DN99DENATestMockObjFactoryForStateWithDescriptionBase.java) |

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
