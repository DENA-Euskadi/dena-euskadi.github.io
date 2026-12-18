# :material-database-outline: Campos Comunes (Base Fields)

> - **Versión:** `v{{ dena.version }}`
> - **Fecha:** {{ dena.date }}
> - **Código:** [DN00DENADataExchangedObjectBase.java]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DENADataExchangedObjectBase.java)

## Descripción

Todos los objetos de datos intercambiados en DATA-RETRIEVE heredan un conjunto de campos comunes de la clase base `DN00DENADataExchangedObjectBase`. Este documento describe esos campos.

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
    BASE["<b>DN00DENADataExchangedObjectBase</b><br/><i>Clase base de todos los objetos</i>"]

    BASE --> OID["oid<br/><i>Identificador técnico único</i>"]
    BASE --> ID["id<br/><i>Identificador de negocio</i>"]
    BASE --> URLS["urls[]<br/><i>value · lang · tags</i>"]
    BASE --> CHANGED["lastChangedAt<br/><i>última modificación en origen</i>"]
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

| Color | Significado |
|-------|-------------|
| 🟣 Violeta | Clase base abstracta |
| 🔵 Azul claro | Campos obligatorios (oid, id) |
| 🟢 Verde | URLs de acceso |
| 🟡 Amarillo | Campos opcionales (refs autocompletados por DENA) |
| 🟤 Marrón | Lista de unidades orgánicas participantes (opcional) |

---

## Campos heredados por todos los objetos

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|:-----------:|-------------|
| `oid` | `OID` | ✅ | Identificador técnico único asignado por el sistema de la administración |
| `id` | `ID` | ✅ | Identificador de negocio legible (asignado por la administración) |
| `urls` | `Array` | ❌ | URLs de acceso al objeto en la sede electrónica |
| `lastChangedAt` | `Instant` | ✅ | Última modificación del dato en el origen. **Muy importante**: DENA-CORE lo usa para calcular el estado NEW/UPDATED/UNCHANGED en la UI |
| `originAdmin` | `OrgAdminRef` | ❌ | Referencia a la administración de origen. Si no se proporciona, DENA la completa automáticamente |
| `aboutPerson` | `PersonRef` | ❌ | Referencia a la persona sobre la que trata el objeto. Si no se proporciona, DENA la completa automáticamente |
| `participatingOrgUnits` | `Array` | ❌ | Unidades orgánicas de la administración que intervienen en el dato, cada una con su rol. Ver [detalle](#detalle-de-participatingorgunits) |

---

## Detalle de `lastChangedAt`

Instante (formato ISO 8601) de la última modificación del dato **en el sistema de origen de la administración**. Es un campo clave: DENA-CORE lo compara con la última vez que ese tipo de dato fue recuperado de la administración para decidir el estado NEW/UPDATED/UNCHANGED que muestra la UI. Si `lastChangedAt` es más reciente que la última recuperación, el dato se marca como NEW/UPDATED.

!!! warning "Rellena siempre `lastChangedAt` en cada objeto que devuelvas"

    Este campo es **muy importante** para la experiencia de la persona en DENA-APP: es lo que permite a la UI marcar un dato como **nuevo o actualizado**. Si tu *data provider* no informa `lastChangedAt` (o lo deja fijo), DENA no podrá distinguir qué datos son novedad y la persona no verá los avisos de "nuevo/actualizado" correctamente.

    Normalmente sale de la misma columna que usas para detectar cambios en [Metadata-Sync](../../metadata-sync/index.md): `COALESCE(LAST_UPDATED_AT, CREATED_AT)`.

```json
{
  "lastChangedAt": "2026-08-19T08:07:56.742Z"
}
```

---

## Detalle de `originAdmin`

Identifica la **administración a la que pertenece el dato**. Es una [OrgAdminRef](../../semantica-base/modelo/org-admin-ref.md) y debe estar dada de alta en DENA. Para indicar un departamento de esa administración, usa [`participatingOrgUnits`](#detalle-de-participatingorgunits).

Basta con **uno** de estos campos. DENA obtiene el resto de su directorio:

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador de la administración (por ejemplo, su NIF) |
| `dir3Id` | Código DIR3 |
| `oid` | Identificador interno de DENA |

```json
{
  "originAdmin": { "id": "S4833001C" }
}
```

Es opcional. Envíalo cuando el dato **no pertenezca a la administración que responde**, por ejemplo si un mismo sistema sirve datos de varias administraciones.

!!! info "Se rellena automáticamente (desde la versión 0.5.41)"
    Si `originAdmin` no se envía o llega vacío, DENA lo completa con la administración de la petición original. Lo mismo ocurre con [`aboutPerson`](#detalle-de-aboutperson). DENA solo completa estos campos cuando no vienen informados.

---

## Detalle de `aboutPerson`

Identifica a la persona a la que se refiere el dato. Es una [PersonRef](../../semantica-base/modelo/person-ref.md). Es opcional porque DENA la completa con la persona del contexto de la petición.

```json
{
  "aboutPerson": {
    "oid": "DAA35E71-5B28-44BF-9DAE-A412E1CEC538",
    "id": "12345678A"
  }
}
```

---

## Detalle de `urls`

Array de URLs que permiten acceder al objeto en la sede electrónica. Cada elemento tiene la siguiente estructura:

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

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|:-----------:|-------------|
| `value` | `String` | ✅ | URL completa (HTTPS) |
| `lang` | `String` | ❌ | Idioma de la URL: `SPANISH`, `BASQUE`, `ENGLISH` |
| `tags` | `Array<String>` | ❌ | Etiquetas para clasificar la URL |

### Tags comunes

| Tag | Uso |
|-----|-----|
| `default` | URL principal de acceso al objeto |
| `payment` | URL de pago (en objetos de tipo pago) |
| `payment-receipt` | URL del justificante de pago |

---

## Detalle de `participatingOrgUnits`

Lista de las **unidades orgánicas** de la administración (departamentos, áreas, servicios…) que intervienen en el dato, cada una con su **rol**. Es opcional y cualquier tipo de dato puede llevarla. A diferencia de `originAdmin`, que identifica a la administración, este campo indica qué unidades de esa administración intervienen.

Sirve para señalar quién gestiona, resuelve o atiende las consultas de un dato cuando hay varias unidades implicadas. El orden importa: si DENA necesita una sola unidad y no se le pide un rol concreto, toma la **primera** de la lista, así que envía primero la principal. Si hay varias con el mismo rol, se usa la primera con ese rol. Si solo conoces una unidad, envía solo esa, y usa `OTHER` si ningún rol encaja.

Cada elemento lleva siempre estos dos campos:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `orgUnit` | `Object` | La unidad orgánica: identificadores (`oid`, `id`, `dir3Id`), nombre por idioma y URLs. Su estructura está en [Unidad Orgánica](./unidad-organica.md) |
| `role` | `String` (enum) | El papel que desempeña esa unidad en el dato |

### Roles (`role`)

| Código | Descripción |
|--------|-------------|
| `RESPONSIBLE` | Unidad responsable |
| `MANAGING` | Unidad gestora (tramitadora) |
| `INFORMER` | Unidad informante |
| `SOLVER` | Unidad resolutora |
| `OTHER` | Otro rol |

Ejemplo con dos unidades:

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

Los campos obligatorios de `orgUnit` y las recomendaciones para rellenarlo están en [Unidad Orgánica](./unidad-organica.md).

---

## Ejemplo completo con campos comunes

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
  "...": "campos específicos del objeto"
}
```

---

## Notas para la administración

- Los campos `originAdmin` y `aboutPerson` son **opcionales**. Si la administración no los incluye, DENA los completará automáticamente a partir del contexto de la petición.
- El campo `participatingOrgUnits` es **opcional**. Si lo envías, el orden importa: la primera unidad es la que se toma por defecto. Ver [detalle](#detalle-de-participatingorgunits).
- Se recomienda incluir al menos una URL con tag `default` por cada idioma soportado (castellano y euskera como mínimo).
- El campo `oid` debe ser único dentro del sistema de la administración para ese tipo de objeto.
- El campo `id` debe ser el identificador de negocio que la persona ciudadana reconoce (ej: número de expediente visible en la sede).

---

## Objetos que heredan estos campos

| Tipo (`type`) | Objeto | Documento |
|---------------|--------|-----------|
| `administrativeServiceProcedureRecord` | Expediente | [expediente.md](./expediente.md) |
| `administrativeNotice` | Notificación | [notificacion.md](./notificacion.md) |
| `oneOffPayment` | Pago único | [pago.md](./pago.md) |
| `directDebitPayment` | Domiciliación | [pago.md](./pago.md) |
| `scheduleItem` | Cita | [cita.md](./cita.md) |
| `personData` | Datos de persona | [persona.md](./persona.md) |
| `personCredential` | Credencial de Persona | [credencial-persona.md](./credencial-persona.md) |
| `personCredentialForBasqueLanguageDegree` | Acreditación Euskera | [credencial-persona.md](./credencial-persona.md) |
| `economicBenefit` | Beneficio Económico | [beneficio-economico.md](./beneficio-economico.md) |
| `administrativeLedger` | Libro Registro (Entradas/Salidas) | [libro-registro.md](./libro-registro.md) |
| `administrativePersonRegister` | Registro de Persona | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForHousingPEV` | Registro Prestación Vivienda (PEV) | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForLastWill` | Registro Últimas Voluntades | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForRevisionPEV` | Revisión PEV | [registro-persona.md](./registro-persona.md) |
| `personEnrollment` | Matrícula | [matricula.md](./matricula.md) |
| `personAcademicEnrollment` | Matrícula Académica | [matricula.md](./matricula.md) |
| `personMedicalData` | Datos Médicos | [datos-medicos.md](./datos-medicos.md) |

Ver también: [`DN00DataTypeEnum.java`]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DataTypeEnum.java) — enumerado con todos los tipos de datos disponibles.




---

## 🔗 Código fuente

| Clase | Repositorio |
|-------|-------------|
| DN00DENADataExchangedObjectBase | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DENADataExchangedObjectBase.java) |
| DN00OrgUnitReference | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitReference.java) |
| DN00OrgUnitReferenceWithRole | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitReferenceWithRole.java) |
| DN00OrgUnitRole | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitRole.java) |


---

## 🧪 Tests y ejemplos

> Repositorio: [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

| Mock Factory | Repositorio |
|--------------|-------------|
| DN99DENATestMockObjFactoryForStateWithDescriptionBase | [Ver código]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/DN99DENATestMockObjFactoryForStateWithDescriptionBase.java) |






<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
