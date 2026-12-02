# :material-account-circle: Pertsona (PersonData)

> - **Bertsioa:** `v{{ dena.version }}`
> - **Data:** {{ dena.date }}
> - **Mota ID (DataTypeID):** `PERSON_DATA`
> - **Testa:** [DN99DENATestMockObjFactoryForPersonData.java]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/persondata/DN99DENATestMockObjFactoryForPersonData.java)
> - **Kodea:** [DN00PersonData.java]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonData.java)

## Deskribapena

**PersonData** ereduak (`DN00PersonData`) administrazioaren eta DENAren artean trukatutako herritarren datuak adierazten ditu: kontaktu-informazioa eta banku-kontuaren datuak.

!!! warning "Identifikatu GABEKO objektua — oid eta id gabe"
    `DN00PersonData`-k `DN00DENADataExchangedNOTIdentifiedObject` hedatzen du `DN00DENADataExchangedObjectBase` erabiliz beharrean. Horrek esan nahi du objektu honek **EZ dituela** `oid` eta `id` eremuak, baina **BAI dituela** `lastChangedAt`, `urls`, `originAdmin` eta `aboutPerson` (`DN00DENADataExchangedNOTIdentifiedObject` oinarrizko klasetik heredatuak).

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

| Kolorea | Esanahia |
|---------|----------|
| 🟠 Laranja | Objektu nagusia (PersonData) |
| 🔵 Urdin argia | Datu-blokeak (bildumak) |
| 🟢 Berde argia | Bilduma bakoitzeko banako itemak |

---

## 🔗 Iturburu-kodea

| Klasea | Biltegia |
|--------|----------|
| DN00PersonData | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonData.java) |
| DN00PersonDataCollection | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataCollection.java) |
| DN00PersonDataItemBase | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemBase.java) |
| DN00PersonDataItemForContact | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemForContact.java) |
| DN00PersonDataItemForBankAccount | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataItemForBankAccount.java) |
| DN00PersonDataCategory | [Ikusi kodea]({{ repos.common_data_api_blob }}/denaCommonDataAPIPersonDataModelClasses/src/main/java/dena/api/data/model/persondata/DN00PersonDataCategory.java) |

---

## 🧪 Testak eta adibideak

> Biltegia: [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

| Mock Factory | Biltegia |
|--------------|----------|
| DN99DENATestMockObjFactoryForPersonData | [Ikusi kodea]({{ repos.interop_test_blob }}/denaTestCommonDataClasses/src/main/java/dena/test/common/data/persondata/DN99DENATestMockObjFactoryForPersonData.java) |

---

## PersonData — JSON atributuak

| Eremua | Mota | Derrigorrez | Adibidea | Deskribapena |
|--------|------|:-----------:|----------|--------------|
| `type` | `String` | ✅ | `"personData"` | Diskriminatzaile polimorfikoa |
| ~~`oid`~~ | — | — | — | **Ez da existitzen** mota honetan |
| ~~`id`~~ | — | — | — | **Ez da existitzen** mota honetan |
| `lastChangedAt` | `Instant` | ✅ | `"2025-10-20T22:00:00Z"` | Datuaren azken aldaketa jatorriko administrazioan, UTCn. DENA-COREk datu-mota hau azkenekoz berreskuratu zuen unearekin alderatzen du: geroagokoa bada, datua NEW/UPDATED gisa erakusten da; bestela, UNCHANGED gisa |
| `originAdmin` | `Object` | ❌ | *(ikusi [Eremu komunak](./campos-comunes.md#originadmin-en-xehetasuna))* | Jatorriko administrazioa. Bidaltzen ez bada, DENA-COREk osatzen du |
| `aboutPerson` | `Object` | ❌ | *(ikusi [Eremu komunak](./campos-comunes.md#aboutperson-en-xehetasuna))* | Datuak aipatzen duen pertsona. Bidaltzen ez bada, DENA-COREk osatzen du |
| `urls` | `Array` | ❌ | *(ikusi [Eremu komunak](./campos-comunes.md#urls-en-xehetasuna))* | Egoitza elektronikoko datuaren estekak |
| `contactData` | `Object` | ❌ | *(ikusi [Kontaktu-datuak](#kontaktu-datuak-contactdata))* | Kontaktu-datuen bilduma |
| `contactData.dataCategory` | `String` | ✅ | `"CONTACT"` | Beti `"CONTACT"` kontaktu-datuetarako |
| `contactData.dataItems` | `Array` | ✅ | — | Kontaktu-itemen zerrenda |
| `contactData.dataItems[].id` | `String` | ✅ | `"CONTACT-DATA-99949992L"` | Itemaren identifikatzailea |
| `contactData.dataItems[].scope` | `String` (enum) | ❌ | `"WHEN_INDIVIDUAL"` | Kontaktu-datua aplikatzen den esparrua (ikusi [Esparrua](#datuaren-esparrua-scope)) |
| `contactData.dataItems[].data` | `Object` | ✅ | *(ikusi [ContactInfo-ren egitura](#contactinfo-ren-egitura))* | Kontaktu-informazioa: emailak, telefonoak, posta-helbidea eta hizkuntza hobetsia |
| `bankAccountData` | `Object` | ❌ | *(ikusi [Banku-datuak](#banku-datuak-bankaccountdata))* | Banku-kontuen datuen bilduma |
| `bankAccountData.dataCategory` | `String` | ✅ | `"BANK_ACCOUNT"` | Beti `"BANK_ACCOUNT"` |
| `bankAccountData.dataItems` | `Array` | ✅ | — | Banku-kontuen zerrenda |
| `bankAccountData.dataItems[].id` | `String` | ✅ | `"BANK-ACCOUNT-99949992L"` | Itemaren identifikatzailea |
| `bankAccountData.dataItems[].scope` | `String` (enum) | ❌ | `"WHEN_INDIVIDUAL"` | Banku-datua aplikatzen den esparrua (ikusi [Esparrua](#datuaren-esparrua-scope)) |
| `bankAccountData.dataItems[].data` | `String` | ✅ | `"ES9121000418450200051332"` | IBAN edo beste banku-kontu identifikatzaile bat |

---

## Datuaren esparrua (`scope`)

Item bakoitzak, kontaktukoa zein bankukoa, pertsonaren zein egoeratan aplikatzen den adieraz dezake. Horri esker, pertsona berak datu desberdinak izan ditzake partikular, autonomo, besteren konturako langile edo enplegatu publiko gisa jarduten duenaren arabera.

| Balioa | Noiz aplikatzen den |
|--------|---------------------|
| `WHEN_INDIVIDUAL` | Pertsonak partikular gisa jarduten duenean |
| `WHEN_SELF_EMPLOYED` | Langile autonomo gisa jarduten duenean |
| `WHEN_THIRD_PARTY_EMPLOYED` | Besteren konturako langile gisa jarduten duenean |
| `WHEN_PUBLIC_SERVANT` | Enplegatu publiko gisa jarduten duenean |

!!! warning "Erabili balio osoa"
    Balioek beti daramate `WHEN_` aurrizkia: `WHEN_INDIVIDUAL` bidaltzen da, ez `INDIVIDUAL`. Taulako lau balioak bakarrik dira baliozkoak.

---

## Kontaktu-datuak (`contactData`)

`contactData`-k pertsonaren kontaktu-datuak biltzen ditu. `dataItems`-eko elementu bakoitza hiru eremu dituen **item** bat da:

| Eremua | Deskribapena |
|--------|--------------|
| `id` | Itemaren identifikatzailea (adib. `CONTACT-DATA-99949992L`) |
| `scope` | Aplikatzen den esparrua (ikusi [Esparrua](#datuaren-esparrua-scope)) |
| `data` | Kontaktua bera: `ContactInfo` objektu bat |

### `ContactInfo`-ren egitura

`data` eremua `ContactInfo` objektu bat da (r01f mota). Pertsonarekin harremanetan jartzeko kanal guztiak objektu bakar batean biltzen ditu.

| Eremua | Mota | Deskribapena |
|--------|------|--------------|
| `id` | `String` | Kontaktuaren beraren aukerako identifikatzailea (adib. `CONTACT-1343545`). Ez da itemaren `id` bera (`CONTACT-DATA-99949992L`) |
| `private` | `boolean` | `true` datua pribatua bada eta ez bada publikoki erakutsi behar (adibidez open data-n). Kanal bakoitzak bere `private` ere badu |
| `emailChannels` | `Array` | Helbide elektronikoak (ikusi [Email kanala](#email-kanala)) |
| `phoneChannels` | `Array` | Telefonoak (ikusi [Telefono kanala](#telefono-kanala)) |
| `socialNetworkChannels` | `Array` | Sare sozialak. Ez da adibidean agertzen |
| `webSiteChannels` | `Array` | Webguneak. Ez da adibidean agertzen |
| `preferredLanguage` | `String` | Pertsonak arreta jasotzeko nahiago duen hizkuntza (adib. `SPANISH`, `BASQUE`) |
| `geoPosition` | `Object` | Posta-helbidea eta kokapen geografikoa (ikusi [Posta-helbidea](#posta-helbidea-geoposition)) |

`ContactInfo` ereduak ez du eremurik derrigorrezkotzat jotzen; beraz, kontaktu batek, adibidez, email bat edo helbide bat bakarrik eraman dezake. Bidali dituzun kanalak bakarrik.

#### Email kanala

| Eremua | Mota | Adibidea | Deskribapena |
|--------|------|----------|--------------|
| `addr` | `String` | `"dena_test@test.com"` | Helbide elektronikoa |
| `default` | `boolean` | `true` | `true` pertsonaren email lehenetsia bada |
| `private` | `boolean` | `false` | `true` ez bada publikoki erakutsi behar |
| `usage` | `String` (enum) | `"PERSONAL"` | Kanalaren erabilera: `ANY`, `WORK`, `PERSONAL`, `COMPANY` edo `OTHER` |
| `usageDetails` | `String` | — | Erabilera deskribatzen duen testu librea. `usage` `OTHER` denerako pentsatua |

#### Telefono kanala

| Eremua | Mota | Adibidea | Deskribapena |
|--------|------|----------|--------------|
| `number` | `String` | `"943123456"` | Telefono-zenbakia |
| `extension` | `String` | — | Luzapena, baldin badago |
| `type` | `String` (enum) | `"MOBILE"` | Linea mota: `MOBILE`, `NORMAL` edo `FAX`. Adierazten ez bada, `MOBILE` hartzen da |
| `default` | `boolean` | `false` | `true` telefono lehenetsia bada |
| `private` | `boolean` | `false` | `true` ez bada publikoki erakutsi behar |
| `usage` | `String` (enum) | `"PERSONAL"` | Kanalaren erabilera: `ANY`, `WORK`, `PERSONAL`, `COMPANY` edo `OTHER` |
| `usageDetails` | `String` | — | Erabilera deskribatzen duen testu librea. `usage` `OTHER` denerako pentsatua |

`emailChannels` eta `phoneChannels` zerrendak dira; beraz, kontaktu berak hainbat email eta telefono eraman ditzake (adibideak bi mugikor ditu).

#### Posta-helbidea (`geoPosition`)

Pertsona non bizi den deskribatzen du, testuan zein katalogo geografikoetako kodeen bidez.

| Eremua | Mota | Deskribapena |
|--------|------|--------------|
| `address` | `String` | Helbide osoa testuan, hizkuntzaren mendekoa ez dena |
| `directions` | `Object` | Jarraibide gehigarriak, bat hizkuntza bakoitzeko (`SPANISH`, `BASQUE`). Ikusi [Language Texts](../../semantica-base/modelo/language-texts.md) |
| `zipCode` | `String` | Posta-kodea |
| `stairWay` | `String` | Eskailera |
| `floor` | `String` | Solairua |
| `door` | `String` | Atea |
| `territory`, `state`, `country`, `county`, `region`, `municipality`, `locality`, `district`, `neighborhood`, `street`, `portal` | `Object` | Banaketa geografikoa. Bakoitzak `name` (izena) eta `oid` (katalogoko kodea) onartzen ditu. Bidali ezagutzen dituzun mailak: adibidean, `territory`-k `name` bakarrik darama |
| `position2D` | `Object` | Koordenatuak: `standard` (erreferentzia-sistema: `ETRS89`, `GOOGLE` edo `ED50`), `x` eta `y` |

`address`-eko testuak eta banakatutako eremuek (`street`, `municipality`, etab.) helbide bera deskribatzen dute: lehenak testu librean eta besteek beren katalogo-kodearekin.

`oid` geografikoak testua dira, ez zenbakiak: komatxo artean doaz eta ezkerreko zeroak gordetzen dituzte (adibidez, `"069"` udalerria edo `"04"` eskualdea).

`position2D.standard`-eko erreferentzia-sistemak zehazten du nola irakurtzen diren `x` eta `y`:

| `standard` | EPSG kodea | Nola adierazten diren `x` eta `y` |
|------------|------------|-----------------------------------|
| `ETRS89` | `EPSG:25830` | UTM 30N zonako koordenatuak, metrotan. Horregatik dira handiak `x` eta `y` adibidean |
| `GOOGLE` | `EPSG:4326` | WGS84, GPSen sistema. Koordenatuak gradutan |
| `ED50` | `EPSG:4230` | ED50 (Europako datuma) |

!!! info "Katalogo geografikoak"
    Orri honek helbidearen forma deskribatzen du, ez katalogo geografikoetako balioak (probintziaren, udalerriaren, kalearen `oid`-a, etab.). Kode baliozkoen zerrenda behar baduzu, jarri harremanetan DENA taldearekin.

---

## Banku-datuak (`bankAccountData`)

`bankAccountData`-ko item bakoitzaren `data` eremua `String` bat da IBAN edo beste banku-kontu identifikatzaile bat duena (r01f `FinantialIDs.BankAccountID` mota).

Kontaktuan bezala, item bakoitzak bere `id` eta `scope` ditu, eta `dataItems` zerrenda bat da.

---

## JSON adibidea

Email bat, bi telefono, hizkuntza hobetsia eta posta-helbidea bere banaketa geografiko osoarekin ditu. [DN99DENATestMockObjFactoryForPersonData](#testak-eta-adibideak) mock factory-ak eraikitzen duen objektuari dagokio; han ikus dezakezu Javan nola muntatzen den.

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

### Nola irakurri adibidea

Adibidea pertsona baten `PersonData` bat da, kontaktu-item bakar batekin eta banku-kontu bakar batekin, biak `WHEN_INDIVIDUAL` esparruarekin.

- **`bankAccountData`**: kontu bat, zeinaren `data` zuzenean IBANa den.
- **`contactData`**: item bat, zeinaren `data` `ContactInfo` bat den, honekin:
    - lehenetsi gisa markatutako email pertsonal bat,
    - bi telefono mugikor pertsonal,
    - `SPANISH` hizkuntza hobetsia,
    - Donostiako posta-helbide bat, bere banaketa geografikoarekin, gaztelaniaz eta euskaraz idatzitako jarraibideekin eta ETRS89 koordenatuekin.
- **`lastChangedAt`**: jatorriko azken aldaketaren unea. DENA-COREk erabiltzen du datua NEW, UPDATED edo UNCHANGED den kalkulatzeko.

!!! note "Sartu gabeko aukerako eremuak"
    Adibideak ez ditu `urls`, `originAdmin` eta `aboutPerson` eramaten. Aukerakoak dira: `originAdmin` eta `aboutPerson` bidaltzen ez badira, DENA-COREk osatzen ditu. Haien formatua [Eremu komunak](./campos-comunes.md) orrian dago.

---

## Ohar garrantzitsuak

- `DN00PersonData`-k `DN00DENADataExchangedNOTIdentifiedObject` hedatzen du, oinarrizko klase arrunta ez. Hori dela eta **ez ditu** `oid` eta `id`, baina **bai ditu** `lastChangedAt`, `urls`, `originAdmin` eta `aboutPerson`.
- `contactData`-ko item bakoitzaren `data` eremua r01f-ko `ContactInfo` bat da. Bidali dituzun kanalak bakarrik; ikusi [ContactInfo-ren egitura](#contactinfo-ren-egitura).
- `lastChangedAt` UTCn joan behar da (`Z` atzizkiarekin) eta jatorriko azken aldaketa islatu: haren mende dago DENAk datua berri, eguneratu edo aldaketarik gabe gisa erakustea.
- `bankAccountData`-ko item bakoitzaren `data` eremua zuzenean `String` bat da kontu-zenbakiarekin (IBAN edo beste formatu bat).
- Itemen `scope` enumerazio bat da (`WHEN_INDIVIDUAL`, `WHEN_SELF_EMPLOYED`, `WHEN_THIRD_PARTY_EMPLOYED`, `WHEN_PUBLIC_SERVANT`).


---

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
