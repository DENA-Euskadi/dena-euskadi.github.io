# :material-database-outline: Eremu Komunak (Base Fields)

> - **Bertsioa:** `v{{ dena.version }}`
> - **Data:** {{ dena.date }}
> - **Kodea:** [DN00DENADataExchangedObjectBase.java]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DENADataExchangedObjectBase.java)

## Deskribapena

DATA-RETRIEVE-n trukatutako datu-objektu guztiek eremu komunen multzo bat heredatzen dute `DN00DENADataExchangedObjectBase` oinarrizko klasetik. Dokumentu honek eremu horiek deskribatzen ditu.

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
    BASE["<b>DN00DENADataExchangedObjectBase</b><br/><i>Objektu guztien oinarrizko klasea</i>"]

    BASE --> OID["oid<br/><i>Identifikatzaile tekniko bakarra</i>"]
    BASE --> ID["id<br/><i>Negozio-identifikatzailea</i>"]
    BASE --> URLS["urls[]<br/><i>value · lang · tags</i>"]
    BASE --> CHANGED["lastChangedAt<br/><i>azken aldaketa jatorrian</i>"]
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

| Kolorea | Esanahia |
|---------|----------|
| 🟣 Morea | Oinarrizko klase abstraktua |
| 🔵 Urdin argia | Derrigorrezko eremuak (oid, id) |
| 🟢 Berde | Sarbide-URLak |
| 🟡 Horia | Aukerako eremuak (DENAk automatikoki osatutako erreferentziak) |
| 🟤 Marroia | Unitate organiko parte-hartzaileen zerrenda (aukerakoa) |

---

## Objektu guztiek heredatzen dituzten eremuak

| Eremua | Mota | Derrigorrez | Deskribapena |
|--------|------|:-----------:|--------------|
| `oid` | `OID` | ✅ | Administrazioaren sistemak esleitutako identifikatzaile tekniko bakarra |
| `id` | `ID` | ✅ | Negozio-identifikatzaile irakurgarria (administrazioak esleitua) |
| `urls` | `Array` | ❌ | Egoitza elektronikoko objekturako sarbide-URLak |
| `lastChangedAt` | `Instant` | ✅ | Datuaren azken aldaketa jatorrian. **Oso garrantzitsua**: DENA-COREk erabiltzen du UIan NEW/UPDATED/UNCHANGED egoera kalkulatzeko |
| `originAdmin` | `OrgAdminRef` | ❌ | Jatorrizko administrazioaren erreferentzia. Ez bada ematen, DENAk automatikoki osatzen du |
| `aboutPerson` | `PersonRef` | ❌ | Objektuak aipatzen duen pertsonaren erreferentzia. Ez bada ematen, DENAk automatikoki osatzen du |
| `participatingOrgUnits` | `Array` | ❌ | Datuan parte hartzen duten administrazioaren unitate organikoak, bakoitza bere rolarekin. Ikusi [xehetasuna](#participatingorgunits-en-xehetasuna) |

---

## `lastChangedAt`-en xehetasuna

Datuaren azken aldaketaren unea (ISO 8601 formatua) **administrazioaren jatorrizko sisteman**. Eremu gakoa da: DENA-COREk administrazioari datu-mota hori azken aldiz berreskuratu zitzaion unearekin alderatzen du, UIan erakusten den NEW/UPDATED/UNCHANGED egoera erabakitzeko. `lastChangedAt` azken berreskuratzea baino berriagoa bada, datua NEW/UPDATED gisa markatzen da.

!!! warning "Bete beti `lastChangedAt` itzultzen duzun objektu bakoitzean"

    Eremu hau **oso garrantzitsua** da pertsonaren esperientziarako DENA-APPn: UIari datu bat **berri edo eguneratu** gisa markatzeko aukera ematen diona da. Zure *data provider*-ak `lastChangedAt` ezartzen ez badu (edo finko uzten badu), DENAk ezin du jakin zein datu den berria eta pertsonak ez ditu "berri/eguneratu" adierazleak zuzen ikusiko.

    Normalean [Metadata-Sync](../../metadata-sync/index.md)-en aldaketak detektatzeko erabiltzen duzun zutabe beretik dator: `COALESCE(LAST_UPDATED_AT, CREATED_AT)`.

```json
{
  "lastChangedAt": "2026-08-19T08:07:56.742Z"
}
```

---

## `originAdmin`-en xehetasuna

**Datua zein administraziorena den** identifikatzen du. [OrgAdminRef](../../semantica-base/modelo/org-admin-ref.md) bat da eta DENAn alta emanda egon behar du. Administrazio horretako sail bat adierazteko, erabili [`participatingOrgUnits`](#participatingorgunits-en-xehetasuna).

Nahikoa da eremu hauetako **bat**. DENAk gainerakoak bere direktoriotik lortzen ditu:

| Eremua | Deskribapena |
|--------|--------------|
| `id` | Administrazioaren identifikatzailea (adibidez, bere IFZ) |
| `dir3Id` | DIR3 kodea |
| `oid` | DENAren barne-identifikatzailea |

```json
{
  "originAdmin": { "id": "S4833001C" }
}
```

Aukerakoa da. Bidali datua **erantzuten duen administrazioarena ez denean**, adibidez sistema berak hainbat administrazioren datuak ematen dituenean.

!!! info "Automatikoki betetzen da (0.5.41 bertsiotik aurrera)"
    `originAdmin` bidaltzen ez bada edo hutsik iristen bada, DENAk jatorrizko eskaeraren administrazioarekin osatzen du. Gauza bera gertatzen da [`aboutPerson`](#aboutperson-en-xehetasuna) eremuarekin. DENAk eremu hauek informatu gabe daudenean bakarrik osatzen ditu.

---

## `aboutPerson`-en xehetasuna

Datuak aipatzen duen herritarra identifikatzen du. [PersonRef](../../semantica-base/modelo/person-ref.md) bat da. Aukerakoa da DENAk eskaeraren testuinguruko pertsonarekin osatzen duelako.

```json
{
  "aboutPerson": {
    "oid": "DAA35E71-5B28-44BF-9DAE-A412E1CEC538",
    "id": "12345678A"
  }
}
```

---

## `urls`-en xehetasuna

Egoitza elektronikoko objekturako sarbidea ematen duten URLen array-a. Elementu bakoitzak egitura hau du:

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

| Eremua | Mota | Derrigorrez | Deskribapena |
|--------|------|:-----------:|--------------|
| `value` | `String` | ✅ | URL osoa (HTTPS) |
| `lang` | `String` | ❌ | URLaren hizkuntza: `SPANISH`, `BASQUE`, `ENGLISH` |
| `tags` | `Array<String>` | ❌ | URLa sailkatzeko etiketak |

### Tag komunak

| Tag | Erabilera |
|-----|-----------|
| `default` | Objekturako sarbide-URL nagusia |
| `payment` | Ordainketa-URLa (ordainketa motako objektuetan) |
| `payment-receipt` | Ordainagiriaren URLa |

---

## `participatingOrgUnits`-en xehetasuna

Datuan parte hartzen duten administrazioaren **unitate organikoen** (sailak, arloak, zerbitzuak…) zerrenda, bakoitza bere **rolarekin**. Aukerakoa da eta edozein datu-motak eraman dezake. `originAdmin`-ek administrazioa identifikatzen du; eremu honek, aldiz, administrazio horretako zein unitatek parte hartzen duten adierazten du.

Hainbat unitate tartean daudenean, datua nork kudeatzen duen, ebazten duen edo datuari buruzko kontsultak nork erantzuten dituen adierazteko balio du. Ordenak axola du: DENAk unitate bakarra behar badu eta rol zehatzik eskatzen ez bazaio, zerrendako **lehenengoa** hartzen du; beraz, bidali lehenik nagusia. Rol bera duten hainbat badaude, rol horretako lehenengoa erabiltzen da. Unitate bakarra ezagutzen baduzu, bidali hori bakarrik, eta erabili `OTHER` rolik egokitzen ez bada.

Elementu bakoitzak beti bi eremu hauek ditu:

| Eremua | Mota | Deskribapena |
|--------|------|--------------|
| `orgUnit` | `Object` | Unitate organikoa: identifikatzaileak (`oid`, `id`, `dir3Id`), hizkuntzaren araberako izena eta URLak. Bere egitura [Unitate Organikoa](./unidad-organica.md) dokumentuan dago |
| `role` | `String` (enum) | Unitate horrek datuan betetzen duen zeregina |

### Rolak (`role`)

| Kodea | Deskribapena |
|-------|--------------|
| `RESPONSIBLE` | Unitate arduraduna |
| `MANAGING` | Unitate kudeatzailea (izapidetzailea) |
| `INFORMER` | Unitate informatzailea |
| `SOLVER` | Unitate ebazlea |
| `OTHER` | Beste rol bat |

Bi unitateko adibidea:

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

`orgUnit`-en derrigorrezko eremuak eta betetzeko gomendioak [Unitate Organikoa](./unidad-organica.md) dokumentuan daude.

---

## Eremu komunekin adibide osoa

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
  "...": "objektuaren eremu espezifikoak"
}
```

---

## Administrazioarentzako oharrak

- `originAdmin` eta `aboutPerson` eremuak **aukerakoak** dira. Administrazioak ez baditu sartzen, DENAk automatikoki osatuko ditu eskaeraren testuingurutik.
- `participatingOrgUnits` eremua **aukerakoa** da. Bidaltzen baduzu, ordenak axola du: lehenengo unitatea da lehenespenez hartzen dena. Ikusi [xehetasuna](#participatingorgunits-en-xehetasuna).
- Gomendatzen da gutxienez `default` tag-arekin URL bat sartzea onartutako hizkuntza bakoitzeko (gaztelania eta euskera gutxienez).
- `oid` eremua bakarra izan behar da administrazioaren sisteman objektu mota horretarako.
- `id` eremua herritarrak ezagutzen duen negozio-identifikatzailea izan behar da (adib.: egoitzan ikusgai dagoen espediente-zenbakia).

---

## Eremu hauek heredatzen dituzten objektuak

| Mota (`type`) | Objektua | Dokumentua |
|---------------|----------|------------|
| `administrativeServiceProcedureRecord` | Espedientea | [expediente.md](./expediente.md) |
| `administrativeNotice` | Jakinarazpena | [notificacion.md](./notificacion.md) |
| `oneOffPayment` | Ordainketa bakarra | [pago.md](./pago.md) |
| `directDebitPayment` | Domiziliazioa | [pago.md](./pago.md) |
| `scheduleItem` | Hitzordua | [cita.md](./cita.md) |
| `personData` | Pertsona-datuak | [persona.md](./persona.md) |
| `personCredential` | Pertsonaren Egiaztagiria | [credencial-persona.md](./credencial-persona.md) |
| `personCredentialForBasqueLanguageDegree` | Euskarako Akreditazioa | [credencial-persona.md](./credencial-persona.md) |
| `economicBenefit` | Prestazioa | [beneficio-economico.md](./beneficio-economico.md) |
| `administrativeLedger` | Erregistro Liburua (Sarrerak/Irteerak) | [libro-registro.md](./libro-registro.md) |
| `administrativePersonRegister` | Pertsona Erregistroa | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForHousingPEV` | PEV Etxebizitza Erregistroa | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForLastWill` | Azken Borondateen Erregistroa | [registro-persona.md](./registro-persona.md) |
| `administrativePersonRegisterForRevisionPEV` | PEV Berrikuspena | [registro-persona.md](./registro-persona.md) |
| `personEnrollment` | Matrikula | [matricula.md](./matricula.md) |
| `personAcademicEnrollment` | Matrikula Akademikoa | [matricula.md](./matricula.md) |
| `personMedicalData` | Datu Medikoak | [datos-medicos.md](./datos-medicos.md) |

Ikusi baita ere: [`DN00DataTypeEnum.java`]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DataTypeEnum.java) — eskuragarri dauden datu-mota guztiekin enumeratua.




---

## 🔗 Iturburu-kodea

| Klasea | Biltegia |
|--------|----------|
| DN00DENADataExchangedObjectBase | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/DN00DENADataExchangedObjectBase.java) |
| DN00OrgUnitReference | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitReference.java) |
| DN00OrgUnitReferenceWithRole | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitReferenceWithRole.java) |
| DN00OrgUnitRole | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIModelClasses/src/main/java/dena/api/data/model/org/DN00OrgUnitRole.java) |


---

## 🧪 Testak eta adibideak

> Biltegia: [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

| Mock Factory | Biltegia |
|--------------|----------|
| DN99DENATestMockObjFactoryForStateWithDescriptionBase | [Ikusi kodea]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/DN99DENATestMockObjFactoryForStateWithDescriptionBase.java) |

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
