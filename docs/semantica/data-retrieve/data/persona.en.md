# :material-account-circle: Person (PersonData)

> - **Version:** `v{{ dena.version }}`
> - **Date:** {{ dena.date }}
> - **Type ID (DataTypeID):** `PERSON_DATA`
> - **Test:** [DN99DENATestMockObjFactoryForPersonData.java]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/persondata/DN99DENATestMockObjFactoryForPersonData.java)
> - **Code:** [DN00PersonData.java]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonData.java)

## Description

The **PersonData** model (`DN00PersonData`) represents the data of a person exchanged between the administration and DENA: contact information and bank account data.

!!! warning "NOT identified object — no oid or id"
    `DN00PersonData` extends `DN00DENADataExchangedNOTIdentifiedObject` instead of `DN00DENADataExchangedObjectBase`. This means this object **does NOT have** the fields `oid` or `id`, but **DOES have** `lastChangedAt`, `urls`, `originAdmin` and `aboutPerson` (inherited from the base class `DN00DENADataExchangedNOTIdentifiedObject`).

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

| Colour | Meaning |
|--------|---------|
| 🟠 Orange | Main object (PersonData) |
| 🔵 Light blue | Data blocks (collections) |
| 🟢 Light green | Individual items within each collection |

---

## 🔗 Source code

| Class | Repository |
|-------|------------|
| DN00PersonData | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonData.java) |
| DN00PersonDataCollection | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataCollection.java) |
| DN00PersonDataItemBase | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemBase.java) |
| DN00PersonDataItemForContact | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemForContact.java) |
| DN00PersonDataItemForBankAccount | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemForBankAccount.java) |
| DN00PersonDataCategory | [View code]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataCategory.java) |

---

## 🧪 Tests and examples

> Repository: [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

| Mock Factory | Repository |
|--------------|------------|
| DN99DENATestMockObjFactoryForPersonData | [View code]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/persondata/DN99DENATestMockObjFactoryForPersonData.java) |

---

## PersonData — JSON attributes

| Field | Type | Mandatory | Example | Description |
|-------|------|:---------:|---------|-------------|
| `type` | `String` | ✅ | `"personData"` | Polymorphic discriminator |
| ~~`oid`~~ | — | — | — | **Does not exist** in this type |
| ~~`id`~~ | — | — | — | **Does not exist** in this type |
| `lastChangedAt` | `Instant` | ✅ | `"2025-10-20T22:00:00Z"` | Last change of the data at the origin administration, in UTC. DENA-CORE compares it with the last time it retrieved this data type: if it is later, the data is shown as NEW/UPDATED; otherwise, as UNCHANGED |
| `originAdmin` | `Object` | ❌ | *(see [Common fields](./campos-comunes.md#detail-of-originadmin))* | Origin administration. If not sent, DENA-CORE fills it in |
| `aboutPerson` | `Object` | ❌ | *(see [Common fields](./campos-comunes.md#detail-of-aboutperson))* | Person the data refers to. If not sent, DENA-CORE fills it in |
| `urls` | `Array` | ❌ | *(see [Common fields](./campos-comunes.md#detail-of-urls))* | Links to the data in the e-government portal |
| `contactData` | `Object` | ❌ | *(see [Contact data](#contact-data-contactdata))* | Contact data collection |
| `contactData.dataCategory` | `String` | ✅ | `"CONTACT"` | Always `"CONTACT"` for contact data |
| `contactData.dataItems` | `Array` | ✅ | — | List of contact items |
| `contactData.dataItems[].id` | `String` | ✅ | `"CONTACT-DATA-99949992L"` | Item identifier |
| `contactData.dataItems[].scope` | `String` (enum) | ❌ | `"WHEN_INDIVIDUAL"` | Scope in which the contact data applies (see [Scope](#scope-of-the-data-scope)) |
| `contactData.dataItems[].data` | `Object` | ✅ | *(see [ContactInfo structure](#contactinfo-structure))* | Contact information: emails, phones, postal address and preferred language |
| `bankAccountData` | `Object` | ❌ | *(see [Bank data](#bank-data-bankaccountdata))* | Bank account data collection |
| `bankAccountData.dataCategory` | `String` | ✅ | `"BANK_ACCOUNT"` | Always `"BANK_ACCOUNT"` |
| `bankAccountData.dataItems` | `Array` | ✅ | — | List of bank accounts |
| `bankAccountData.dataItems[].id` | `String` | ✅ | `"BANK-ACCOUNT-99949992L"` | Item identifier |
| `bankAccountData.dataItems[].scope` | `String` (enum) | ❌ | `"WHEN_INDIVIDUAL"` | Scope in which the bank data applies (see [Scope](#scope-of-the-data-scope)) |
| `bankAccountData.dataItems[].data` | `String` | ✅ | `"ES9121000418450200051332"` | IBAN or other bank account identifier |

---

## Scope of the data (`scope`)

Each item, both contact and bank, can state in which situation of the person it applies. This lets the same person have different data depending on whether they act as a private individual, self-employed worker, employee or public servant.

| Value | When it applies |
|-------|-----------------|
| `WHEN_INDIVIDUAL` | When the person acts as a private individual |
| `WHEN_SELF_EMPLOYED` | When they act as a self-employed worker |
| `WHEN_THIRD_PARTY_EMPLOYED` | When they act as an employee of a third party |
| `WHEN_PUBLIC_SERVANT` | When they act as a public servant |

!!! warning "Use the full value"
    Values always carry the `WHEN_` prefix: send `WHEN_INDIVIDUAL`, not `INDIVIDUAL`. Only the four values in the table are valid.

---

## Contact data (`contactData`)

`contactData` groups the person's contact data. Each element of `dataItems` is an **item** with three fields:

| Field | Description |
|-------|-------------|
| `id` | Item identifier (e.g. `CONTACT-DATA-99949992L`) |
| `scope` | Scope in which it applies (see [Scope](#scope-of-the-data-scope)) |
| `data` | The contact itself: a `ContactInfo` object |

### `ContactInfo` structure

The `data` field is a `ContactInfo` object (r01f type). It gathers in a single object all the channels through which the person can be contacted.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | Optional identifier of the contact itself (e.g. `CONTACT-1343545`). It is not the same as the item `id` (`CONTACT-DATA-99949992L`) |
| `private` | `boolean` | `true` if the data is private and must not be exposed publicly (for example in open data). Each channel also has its own `private` |
| `emailChannels` | `Array` | Email addresses (see [Email channel](#email-channel)) |
| `phoneChannels` | `Array` | Phones (see [Phone channel](#phone-channel)) |
| `socialNetworkChannels` | `Array` | Social networks. Not shown in the example |
| `webSiteChannels` | `Array` | Websites. Not shown in the example |
| `preferredLanguage` | `String` | Language in which the person prefers to be attended (e.g. `SPANISH`, `BASQUE`) |
| `geoPosition` | `Object` | Postal address and geographic position (see [Postal address](#postal-address-geoposition)) |

The `ContactInfo` model does not declare any field as mandatory, so a contact can carry, for example, only an email or only an address. Send only the channels you have.

#### Email channel

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `addr` | `String` | `"dena_test@test.com"` | Email address |
| `default` | `boolean` | `true` | `true` if it is the person's default email |
| `private` | `boolean` | `false` | `true` if it must not be exposed publicly |
| `usage` | `String` (enum) | `"PERSONAL"` | Channel usage: `ANY`, `WORK`, `PERSONAL`, `COMPANY` or `OTHER` |
| `usageDetails` | `String` | — | Free text describing the usage. Intended for when `usage` is `OTHER` |

#### Phone channel

| Field | Type | Example | Description |
|-------|------|---------|-------------|
| `number` | `String` | `"943123456"` | Phone number |
| `extension` | `String` | — | Extension, if any |
| `type` | `String` (enum) | `"MOBILE"` | Line type: `MOBILE`, `NORMAL` or `FAX`. If not set, `MOBILE` is assumed |
| `default` | `boolean` | `false` | `true` if it is the default phone |
| `private` | `boolean` | `false` | `true` if it must not be exposed publicly |
| `usage` | `String` (enum) | `"PERSONAL"` | Channel usage: `ANY`, `WORK`, `PERSONAL`, `COMPANY` or `OTHER` |
| `usageDetails` | `String` | — | Free text describing the usage. Intended for when `usage` is `OTHER` |

`emailChannels` and `phoneChannels` are lists, so the same contact can carry several emails and several phones (the example includes two mobiles).

#### Postal address (`geoPosition`)

Describes where the person lives, both as text and through codes from the geographic catalogues.

| Field | Type | Description |
|-------|------|-------------|
| `address` | `String` | Full address as text, language-independent |
| `directions` | `Object` | Additional directions, one per language (`SPANISH`, `BASQUE`). See [Language Texts](../../semantica-base/modelo/language-texts.md) |
| `zipCode` | `String` | Postal code |
| `stairWay` | `String` | Staircase |
| `floor` | `String` | Floor |
| `door` | `String` | Door |
| `territory`, `state`, `country`, `county`, `region`, `municipality`, `locality`, `district`, `neighborhood`, `street`, `portal` | `Object` | Geographic breakdown. Each one accepts `name` and `oid` (catalogue code). Send the levels you know: in the example, `territory` only carries `name` |
| `position2D` | `Object` | Coordinates: `standard` (reference system: `ETRS89`, `GOOGLE` or `ED50`), `x` and `y` |

The `address` text and the broken-down fields (`street`, `municipality`, etc.) describe the same address: the first as free text and the others with their catalogue code.

Geographic `oid` values are text, not numbers: they go in quotes and keep their leading zeros (for example, the municipality `"069"` or the region `"04"`).

The reference system in `position2D.standard` determines how `x` and `y` are read:

| `standard` | EPSG code | How `x` and `y` are expressed |
|------------|-----------|-------------------------------|
| `ETRS89` | `EPSG:25830` | UTM zone 30N coordinates, in metres. That is why `x` and `y` are large values in the example |
| `GOOGLE` | `EPSG:4326` | WGS84, the GPS system. Coordinates in degrees |
| `ED50` | `EPSG:4230` | ED50 (European datum) |

!!! info "Geographic catalogues"
    This page describes the shape of the address, not the values of the geographic catalogues (`oid` of province, municipality, street, etc.). Contact the DENA team if you need the list of valid codes.

---

## Bank data (`bankAccountData`)

The `data` field in each `bankAccountData` item is a `String` containing the IBAN or other bank account identifier (r01f `FinantialIDs.BankAccountID` type).

As with contact data, each item carries its `id` and its `scope`, and `dataItems` is a list.

---

## JSON example

It includes an email, two phones, preferred language and a postal address with its full geographic breakdown. It matches the object built by the mock factory [DN99DENATestMockObjFactoryForPersonData](#tests-and-examples), where you can see how it is assembled in Java.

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

### How to read the example

The example is a `PersonData` of a person with a single contact item and a single bank account, both with scope `WHEN_INDIVIDUAL`.

- **`bankAccountData`**: one account whose `data` is directly the IBAN.
- **`contactData`**: one item whose `data` is a `ContactInfo` with:
    - a personal email marked as default,
    - two personal mobile phones,
    - preferred language `SPANISH`,
    - a postal address in Donostia / San Sebastián, with its geographic breakdown, directions in Spanish and Basque, and ETRS89 coordinates.
- **`lastChangedAt`**: instant of the last change at the origin. DENA-CORE uses it to work out whether the data is NEW, UPDATED or UNCHANGED.

!!! note "Optional fields not included"
    The example does not carry `urls`, `originAdmin` or `aboutPerson`. They are optional: if `originAdmin` and `aboutPerson` are not sent, DENA-CORE fills them in. Their format is in [Common fields](./campos-comunes.md).

---

## Important notes

- `DN00PersonData` extends `DN00DENADataExchangedNOTIdentifiedObject`, **not** the usual base class. For this reason it **does not have** `oid` or `id`, but **does have** `lastChangedAt`, `urls`, `originAdmin` and `aboutPerson`.
- The `data` field in each `contactData` item is an r01f `ContactInfo`. Send only the channels you have; see [ContactInfo structure](#contactinfo-structure).
- `lastChangedAt` must be in UTC (`Z` suffix) and reflect the last change at the origin: it determines whether DENA shows the data as new, updated or unchanged.
- The `data` field in each `bankAccountData` item is directly a `String` containing the account number (IBAN or other format).
- The items' `scope` is an enumeration (`WHEN_INDIVIDUAL`, `WHEN_SELF_EMPLOYED`, `WHEN_THIRD_PARTY_EMPLOYED`, `WHEN_PUBLIC_SERVANT`).


---

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
