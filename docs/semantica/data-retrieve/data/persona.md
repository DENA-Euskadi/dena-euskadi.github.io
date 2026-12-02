# :material-account-circle: Persona (PersonData)

> - **Versión:** `v{{ dena.version }}`
> - **Fecha:** {{ dena.date }}
> - **ID de Tipo (DataTypeID):** `PERSON_DATA`
> - **Test:** [DN99DENATestMockObjFactoryForPersonData.java]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/persondata/DN99DENATestMockObjFactoryForPersonData.java)
> - **Código:** [DN00PersonData.java]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonData.java)

## Descripción

El modelo **PersonData** (`DN00PersonData`) representa los datos de una persona ciudadana intercambiados entre la administración y DENA: información de contacto y datos bancarios.

!!! warning "Objeto NO identificado — sin oid ni id"
    `DN00PersonData` extiende `DN00DENADataExchangedNOTIdentifiedObject` en lugar de `DN00DENADataExchangedObjectBase`. Esto significa que este objeto **NO tiene** los campos `oid` ni `id`, pero **SÍ tiene** `lastChangedAt`, `urls`, `originAdmin` y `aboutPerson` (heredados de la clase base `DN00DENADataExchangedNOTIdentifiedObject`).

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
    PDATA["<b>PersonData</b><br/><i>personData</i>"]

    PDATA --> CONTACT["contactData<br/><i>DN00PersonDataCollection</i>"]
    PDATA --> BANK["bankAccountData<br/><i>DN00PersonDataCollection</i>"]

    CONTACT --> CITEM["dataItems[]<br/><i>id · scope · data</i>"]
    BANK --> BITEM["dataItems[]<br/><i>id · scope · data (IBAN)</i>"]

    style PDATA fill:#ffe6cc,stroke:#d79b00,color:#000000,rx:8,ry:8
    style CONTACT fill:#dae8fc,stroke:#6c8ebf,color:#000000,rx:6,ry:6
    style BANK fill:#dae8fc,stroke:#6c8ebf,color:#000000,rx:6,ry:6
    style CITEM fill:#d5e8d4,stroke:#82b366,color:#000000,rx:6,ry:6
    style BITEM fill:#d5e8d4,stroke:#82b366,color:#000000,rx:6,ry:6
```

| Color | Significado |
|-------|-------------|
| 🟠 Naranja | Objeto principal (PersonData) |
| 🔵 Azul claro | Bloques de datos (colecciones) |
| 🟢 Verde claro | Ítems individuales dentro de cada colección |

---

## 🔗 Código fuente

| Clase | Repositorio |
|-------|-------------|
| DN00PersonData | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonData.java) |
| DN00PersonDataCollection | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataCollection.java) |
| DN00PersonDataItemBase | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemBase.java) |
| DN00PersonDataItemForContact | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemForContact.java) |
| DN00PersonDataItemForBankAccount | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemForBankAccount.java) |
| DN00PersonDataCategory | [Ver código]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataCategory.java) |

---

## 🧪 Tests y ejemplos

> Repositorio: [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

| Mock Factory | Repositorio |
|--------------|-------------|
| DN99DENATestMockObjFactoryForPersonData | [Ver código]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/persondata/DN99DENATestMockObjFactoryForPersonData.java) |

---

## PersonData — Atributos JSON

| Campo | Tipo | Obligatorio | Ejemplo | Descripción |
|-------|------|:-----------:|---------|-------------|
| `type` | `String` | ✅ | `"personData"` | Discriminador polimórfico |
| ~~`oid`~~ | — | — | — | **No existe** en este tipo |
| ~~`id`~~ | — | — | — | **No existe** en este tipo |
| `lastChangedAt` | `Instant` | ✅ | `"2025-10-20T22:00:00Z"` | Última modificación del dato en la administración de origen, en UTC. DENA-CORE lo compara con la última vez que recuperó este tipo de dato: si es posterior, el dato se muestra como NEW/UPDATED; si no, como UNCHANGED |
| `originAdmin` | `Object` | ❌ | *(ver [Campos comunes](./campos-comunes.md#detalle-de-originadmin))* | Administración de origen. Si no se envía, DENA-CORE la completa |
| `aboutPerson` | `Object` | ❌ | *(ver [Campos comunes](./campos-comunes.md#detalle-de-aboutperson))* | Persona a la que se refiere el dato. Si no se envía, DENA-CORE la completa |
| `urls` | `Array` | ❌ | *(ver [Campos comunes](./campos-comunes.md#detalle-de-urls))* | Enlaces al dato en la sede electrónica |
| `contactData` | `Object` | ❌ | *(ver [Datos de contacto](#datos-de-contacto-contactdata))* | Colección de datos de contacto |
| `contactData.dataCategory` | `String` | ✅ | `"CONTACT"` | Siempre `"CONTACT"` para datos de contacto |
| `contactData.dataItems` | `Array` | ✅ | — | Lista de ítems de contacto |
| `contactData.dataItems[].id` | `String` | ✅ | `"CONTACT-DATA-99949992L"` | Identificador del ítem |
| `contactData.dataItems[].scope` | `String` (enum) | ❌ | `"WHEN_INDIVIDUAL"` | Ámbito en el que aplica el dato de contacto (ver [Ámbito](#ambito-del-dato-scope)) |
| `contactData.dataItems[].data` | `Object` | ✅ | *(ver [Estructura de ContactInfo](#estructura-de-contactinfo))* | Información de contacto: emails, teléfonos, dirección postal e idioma preferido |
| `bankAccountData` | `Object` | ❌ | *(ver [Datos bancarios](#datos-bancarios-bankaccountdata))* | Colección de datos bancarios |
| `bankAccountData.dataCategory` | `String` | ✅ | `"BANK_ACCOUNT"` | Siempre `"BANK_ACCOUNT"` |
| `bankAccountData.dataItems` | `Array` | ✅ | — | Lista de cuentas bancarias |
| `bankAccountData.dataItems[].id` | `String` | ✅ | `"BANK-ACCOUNT-99949992L"` | Identificador del ítem |
| `bankAccountData.dataItems[].scope` | `String` (enum) | ❌ | `"WHEN_INDIVIDUAL"` | Ámbito en el que aplica el dato bancario (ver [Ámbito](#ambito-del-dato-scope)) |
| `bankAccountData.dataItems[].data` | `String` | ✅ | `"ES9121000418450200051332"` | IBAN u otro identificador de cuenta bancaria |

---

## Ámbito del dato (`scope`)

Cada ítem, tanto de contacto como bancario, puede indicar en qué situación de la persona aplica. Permite que una misma persona tenga datos distintos según actúe como particular, autónomo, trabajador por cuenta ajena o empleado público.

| Valor | Cuándo aplica |
|-------|---------------|
| `WHEN_INDIVIDUAL` | Cuando la persona actúa a título particular |
| `WHEN_SELF_EMPLOYED` | Cuando actúa como trabajador autónomo |
| `WHEN_THIRD_PARTY_EMPLOYED` | Cuando actúa como trabajador por cuenta ajena |
| `WHEN_PUBLIC_SERVANT` | Cuando actúa como empleado público |

!!! warning "Usa el valor completo"
    Los valores llevan siempre el prefijo `WHEN_`: se envía `WHEN_INDIVIDUAL`, no `INDIVIDUAL`. Solo son válidos los cuatro valores de la tabla.

---

## Datos de contacto (`contactData`)

`contactData` agrupa los datos de contacto de la persona. Cada elemento de `dataItems` es un **ítem** con tres campos:

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador del ítem (ej. `CONTACT-DATA-99949992L`) |
| `scope` | Ámbito en el que aplica (ver [Ámbito](#ambito-del-dato-scope)) |
| `data` | El contacto en sí: un objeto `ContactInfo` |

### Estructura de `ContactInfo`

El campo `data` es un objeto `ContactInfo` (tipo de r01f). Reúne en un único objeto todos los canales por los que contactar con la persona.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `String` | Identificador opcional del propio contacto (ej. `CONTACT-1343545`). No es el mismo que el `id` del ítem (`CONTACT-DATA-99949992L`) |
| `private` | `boolean` | `true` si el dato es privado y no debe exponerse públicamente (por ejemplo en open data). Cada canal tiene además su propio `private` |
| `emailChannels` | `Array` | Direcciones de correo electrónico (ver [Canal de email](#canal-de-email)) |
| `phoneChannels` | `Array` | Teléfonos (ver [Canal de teléfono](#canal-de-telefono)) |
| `socialNetworkChannels` | `Array` | Redes sociales. No aparece en el ejemplo |
| `webSiteChannels` | `Array` | Sitios web. No aparece en el ejemplo |
| `preferredLanguage` | `String` | Idioma en el que la persona prefiere ser atendida (ej. `SPANISH`, `BASQUE`) |
| `geoPosition` | `Object` | Dirección postal y posición geográfica (ver [Dirección postal](#direccion-postal-geoposition)) |

El modelo `ContactInfo` no declara ningún campo como obligatorio, por lo que un contacto puede llevar, por ejemplo, solo un email o solo una dirección. Envía únicamente los canales de los que dispongas.

#### Canal de email

| Campo | Tipo | Ejemplo | Descripción |
|-------|------|---------|-------------|
| `addr` | `String` | `"dena_test@test.com"` | Dirección de correo |
| `default` | `boolean` | `true` | `true` si es el email por defecto de la persona |
| `private` | `boolean` | `false` | `true` si no debe exponerse públicamente |
| `usage` | `String` (enum) | `"PERSONAL"` | Uso del canal: `ANY`, `WORK`, `PERSONAL`, `COMPANY` u `OTHER` |
| `usageDetails` | `String` | — | Texto libre que describe el uso. Pensado para cuando `usage` es `OTHER` |

#### Canal de teléfono

| Campo | Tipo | Ejemplo | Descripción |
|-------|------|---------|-------------|
| `number` | `String` | `"943123456"` | Número de teléfono |
| `extension` | `String` | — | Extensión, si la hay |
| `type` | `String` (enum) | `"MOBILE"` | Tipo de línea: `MOBILE`, `NORMAL` o `FAX`. Si no se indica, se toma `MOBILE` |
| `default` | `boolean` | `false` | `true` si es el teléfono por defecto |
| `private` | `boolean` | `false` | `true` si no debe exponerse públicamente |
| `usage` | `String` (enum) | `"PERSONAL"` | Uso del canal: `ANY`, `WORK`, `PERSONAL`, `COMPANY` u `OTHER` |
| `usageDetails` | `String` | — | Texto libre que describe el uso. Pensado para cuando `usage` es `OTHER` |

`emailChannels` y `phoneChannels` son listas, así que un mismo contacto puede llevar varios emails y varios teléfonos (el ejemplo incluye dos móviles).

#### Dirección postal (`geoPosition`)

Describe dónde vive la persona, tanto en texto como mediante códigos de los catálogos geográficos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `address` | `String` | Dirección completa en texto, independiente del idioma |
| `directions` | `Object` | Indicaciones adicionales, una por idioma (`SPANISH`, `BASQUE`). Ver [Language Texts](../../semantica-base/modelo/language-texts.md) |
| `zipCode` | `String` | Código postal |
| `stairWay` | `String` | Escalera |
| `floor` | `String` | Piso |
| `door` | `String` | Puerta |
| `territory`, `state`, `country`, `county`, `region`, `municipality`, `locality`, `district`, `neighborhood`, `street`, `portal` | `Object` | Desglose geográfico. Cada uno admite `name` (nombre) y `oid` (código del catálogo). Envía los niveles que conozcas: en el ejemplo, `territory` solo lleva `name` |
| `position2D` | `Object` | Coordenadas: `standard` (sistema de referencia: `ETRS89`, `GOOGLE` o `ED50`), `x` e `y` |

El texto de `address` y los campos desglosados (`street`, `municipality`, etc.) describen la misma dirección: el primero en texto libre y los segundos con su código de catálogo.

Los `oid` geográficos son texto, no números: van entre comillas y conservan los ceros a la izquierda (por ejemplo, el municipio `"069"` o la comarca `"04"`).

El sistema de referencia de `position2D.standard` determina cómo se leen `x` e `y`:

| `standard` | Código EPSG | Cómo se expresan `x` e `y` |
|------------|-------------|----------------------------|
| `ETRS89` | `EPSG:25830` | Coordenadas UTM zona 30N, en metros. Por eso en el ejemplo `x` e `y` son valores grandes |
| `GOOGLE` | `EPSG:4326` | WGS84, el sistema de los GPS. Coordenadas en grados |
| `ED50` | `EPSG:4230` | ED50 (datum europeo) |

!!! info "Catálogos geográficos"
    Esta página describe la forma de la dirección, no los valores de los catálogos geográficos (`oid` de provincia, municipio, calle, etc.). Consulta con el equipo DENA si necesitas la lista de códigos válidos.

---

## Datos bancarios (`bankAccountData`)

El campo `data` de cada ítem de `bankAccountData` es un `String` con el IBAN u otro identificador de cuenta bancaria (tipo r01f `FinantialIDs.BankAccountID`).

Al igual que en contacto, cada ítem lleva su `id` y su `scope`, y `dataItems` es una lista.

---

## Ejemplo JSON

Incluye un email, dos teléfonos, idioma preferido y dirección postal con todo su desglose geográfico. Corresponde al objeto que construye el mock factory [DN99DENATestMockObjFactoryForPersonData](#tests-y-ejemplos), donde puedes ver cómo se monta en Java.

<div class="common-highlight" markdown>

```json
{
  "type" : "personData",
  "bankAccountData" : {
    "dataCategory" : "BANK_ACCOUNT",
    "dataItems" : [ {
      "data" : "ES9121000418450200051332",
      "id" : "BANK-ACCOUNT-99949992L",
      "scope" : "WHEN_INDIVIDUAL"
    } ]
  },
  "contactData" : {
    "dataCategory" : "CONTACT",
    "dataItems" : [ {
      "data" : {
        "emailChannels" : [ {
          "addr" : "dena_test@test.com",
          "default" : true,
          "private" : false,
          "usage" : "PERSONAL"
        } ],
        "geoPosition" : {
          "address" : "Kale Nagusia / Calle Mayor, 1, Donostia / San Sebastián",
          "country" : {
            "name" : "España",
            "oid" : "108"
          },
          "county" : {
            "name" : "Gipuzkoa",
            "oid" : "20"
          },
          "directions" : {
            "SPANISH" : "Entrada de ejemplo",
            "BASQUE" : "Adibidezko sarrera"
          },
          "district" : {
            "name" : "Distrito 01",
            "oid" : "22006900000010"
          },
          "door" : "B",
          "floor" : "2",
          "locality" : {
            "name" : "Donostia / San Sebastián",
            "oid" : "12006900000056"
          },
          "municipality" : {
            "name" : "Donostia / San Sebastián",
            "oid" : "069"
          },
          "neighborhood" : {
            "name" : "Centro",
            "oid" : "42006900000210"
          },
          "portal" : {
            "name" : "1",
            "oid" : "82006900111040"
          },
          "position2D" : {
            "standard" : "ETRS89",
            "x" : 582252.700899469,
            "y" : 4797097.444688371
          },
          "region" : {
            "name" : "Donostialdea",
            "oid" : "04"
          },
          "stairWay" : "A",
          "state" : {
            "name" : "Comunidad Autónoma del País Vasco",
            "oid" : "16"
          },
          "street" : {
            "name" : "Kale Nagusia / Calle Mayor",
            "oid" : "132006900000390"
          },
          "territory" : {
            "name" : "Europa"
          },
          "zipCode" : "20003"
        },
        "id" : "CONTACT-1343545",
        "phoneChannels" : [ {
          "default" : false,
          "number" : "943123456",
          "private" : false,
          "type" : "MOBILE",
          "usage" : "PERSONAL"
        }, {
          "default" : false,
          "number" : "678123456",
          "private" : false,
          "type" : "MOBILE",
          "usage" : "PERSONAL"
        } ],
        "preferredLanguage" : "SPANISH",
        "private" : false
      },
      "id" : "CONTACT-DATA-99949992L",
      "scope" : "WHEN_INDIVIDUAL"
    } ]
  },
  "lastChangedAt" : "2025-10-20T22:00:00.0000000Z"
}
```

</div>

### Cómo leer el ejemplo

El ejemplo es un `PersonData` de una persona con un único ítem de contacto y una única cuenta bancaria, ambos con ámbito `WHEN_INDIVIDUAL`.

- **`bankAccountData`**: una cuenta cuyo `data` es directamente el IBAN.
- **`contactData`**: un ítem cuyo `data` es un `ContactInfo` con:
    - un email personal marcado como por defecto,
    - dos teléfonos móviles personales,
    - idioma preferido `SPANISH`,
    - una dirección postal en Donostia / San Sebastián, con su desglose geográfico, indicaciones en castellano y euskera y coordenadas ETRS89.
- **`lastChangedAt`**: instante de la última modificación en el origen. DENA-CORE lo usa para calcular si el dato es NEW, UPDATED o UNCHANGED.

!!! note "Campos opcionales no incluidos"
    El ejemplo no lleva `urls`, `originAdmin` ni `aboutPerson`. Son opcionales: si no se envían `originAdmin` y `aboutPerson`, DENA-CORE los completa. Su formato está en [Campos comunes](./campos-comunes.md).

---

## Notas importantes

- `DN00PersonData` extiende `DN00DENADataExchangedNOTIdentifiedObject`, **no** la clase base habitual. Por eso **no tiene** `oid` ni `id`, pero **sí tiene** `lastChangedAt`, `urls`, `originAdmin` y `aboutPerson`.
- El campo `data` de cada ítem de `contactData` es un `ContactInfo` de r01f. Envía solo los canales de los que dispongas; ver [Estructura de ContactInfo](#estructura-de-contactinfo).
- `lastChangedAt` debe ir en UTC (sufijo `Z`) y reflejar la última modificación en origen: de él depende que DENA muestre el dato como nuevo, actualizado o sin cambios.
- El campo `data` en cada ítem de `bankAccountData` es directamente un `String` con el número de cuenta (IBAN u otro formato).
- El `scope` de los ítems es un enumerado (`WHEN_INDIVIDUAL`, `WHEN_SELF_EMPLOYED`, `WHEN_THIRD_PARTY_EMPLOYED`, `WHEN_PUBLIC_SERVANT`).


---

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
