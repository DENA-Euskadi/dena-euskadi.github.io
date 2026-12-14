# Endpoint Person Push To Admin — Administrazioentzako espezifikazioa

Dokumentu honek deskribatzen du **zure administrazioak zer inplementatu behar duen** DENAk proaktiboki bidaltzen dituen pertsonen aldaketa-jakinarazpenak jasotzeko (*Push* mekanismoa).

---

## Nork nori deitzen dio?

Push-en, **DENA da HTTP bezeroa** eta zure administrazioa zerbitzaria:

``` mermaid
sequenceDiagram
    participant DENA as DENA (bezeroa)
    participant Admin as Zure administrazioa (zerbitzaria)

    Note over DENA: Pertsona bat erregistratu / aldatu / ezabatu da
    DENA->>Admin: POST <konfiguratutako-url-a> (aldaketaren JSON gorputza)
    Admin->>Admin: Aldaketa prozesatu (sortu / eguneratu / ezabatu)
    Admin-->>DENA: 200 OK
```

!!! important "Ez dago aurrez definitutako bide finkorik"

    DENAk **ez** du bide zehatzik ezartzen zure endpointerako. Zure administrazioak DENAn **konfiguratu duen URLan** erakusten du endpointa. DENAk URL **horretara** egingo du `POST`.

    DENAk eskatzen duen gauza bakarra da URLak `POST` bat onartzea `Content-Type: application/json`-ekin eta HTTP egoera-kode egokiarekin erantzutea.

---

## Noiz bidaltzen da?

- DENAk jakinarazpen bat bidaltzen du pertsona bat **sortzen** (`CREATED`), **aldatzen** (`UPDATED`) edo **ezabatzen** (`DELETED`) denean.
- DENAn **pertsonen sinkronizazioko** datu-jatorria (`person-sync`) konfiguratuta duten administrazioek bakarrik jasotzen dute.
- Bidalketa **asinkronoa** da: DENAk aldaketa erregistratzen du eta prozesu periodiko batek handik gutxira bidaltzen du. Ez da berehalakoa.

---

## Eskaera (Request)

### Goiburuak

| Goiburua | Deskribapena |
|----------|--------------|
| `Content-Type` | Beti `application/json` |
| `Authorization` | Zure administrazioak segurtasuna konfiguratuta badu bakarrik (ikus [Autentifikazioa](#autentifikazioa)) |
| `X-DENA-Message-Correlation-Id` | Jakinarazpenaren identifikatzailea. `context.message.correlationId`-en balio bera da |
| `X-DENA-This-TimeStamp` | Bidalketaren unea (*epoch* milisegundoak) |
| `X-DENA-Origin-TimeStamp` | Mezuaren jatorriko unea (*epoch* milisegundoak) |
| `X-DENA-Data-Digest` | `X-DENA-This-TimeStamp` + `X-DENA-Message-Correlation-Id` + gorputzaren SHA-256 laburpena |
| `Content-Digest` | Gorputzaren SHA-256 laburpena |

Laburpen-goiburuek (`*-Digest`) gorputza aldatu ez dela egiaztatzeko aukera ematen dute. Balioztatzea aukerakoa da.

### Gorputza

Gorputza DENAren elkarreragingarritasun-mezu bat da (`DN00PersonInteropPushToAdminNotificationMessage`), bi zatirekin:

- **`context`**: mezuaren trazabilitate-informazioa.
- **`payload`**: pertsonaren datuak dituen jakinarazpena. **Hau da zure administrazioak prozesatu behar duena.**

`UPDATED` baten benetako adibidea:

```json
{
  "context": {
    "message": {
      "type": "PERSON_PUSH_TO_ADMIN_REQ",
      "correlationId": "DA4AC598-222C-4D25-A010-21E554C68575",
      "interopRouteData": [
        { "denaComponentId": "DENA_CORE", "timestamp": "2026-12-11T10:25:40.093990400Z" },
        { "denaComponentId": "DENA_PERSON_ADMIN_SYNC", "timestamp": "2026-12-11T10:25:40.094Z" },
        { "denaComponentId": "DENA_ADMIN_CONNECTOR", "timestamp": "2026-12-11T10:25:40.602Z" }
      ]
    },
    "destinationAdmin": {
      "id": "SANDBOXCIF",
      "oid": "6d9d73d4-3d3d-6d3d-ad3d-3d3d3d3d3011"
    },
    "subjectPerson": {
      "id": "99949992L",
      "oid": "50F3FADF-76AD-41E1-BD19-551B9C7E2911"
    }
  },
  "payload": {
    "syncData": {
      "personRef": {
        "id": "99949992L",
        "oid": "50F3FADF-76AD-41E1-BD19-551B9C7E2911"
      },
      "createDate": "2026-12-01T10:48:15.8892184Z",
      "lastUpdateDate": "2026-12-11T10:25:39.3618925Z",
      "syncEvent": "UPDATED"
    },
    "person": {
      "contactInfo": {
        "emailChannels": [
          { "addr": "test@test.com", "default": true, "private": false, "usage": "PERSONAL" }
        ],
        "phoneChannels": [
          { "default": true, "number": "+34666666667", "private": false, "type": "MOBILE", "usage": "PERSONAL" }
        ],
        "private": false
      },
      "entityVersion": 2,
      "fullName": {
        "name": "NOMBRE",
        "surname": "APELLIDOUNO",
        "surname2": "ACTIVO"
      },
      "id": "99949992L",
      "lastChangeEvent": "UPDATED",
      "numericId": 0,
      "oid": "50F3FADF-76AD-41E1-BD19-551B9C7E2911",
      "personLastUpdateAt": "2026-12-01T10:48:15.8890665Z",
      "trackingInfo": {
        "createdAt": "2026-12-01T10:48:15.8892184Z",
        "lastUpdatedAt": "2026-12-11T10:25:39.3618925Z",
        "lastUpdaterSecurityPrincipalId": "test",
        "lastUpdaterSecurityPrincipalOid": "test"
      }
    }
  }
}
```

!!! note "Datak"

    Data guztiak ISO 8601 UTC formatuan doaz eta segundoetan 9 hamartar arte izan ditzakete (adibidez `2026-12-01T10:48:15.8892184Z`). Ziurtatu zure parserrak onartzen dituela.

### `context`

Ez duzu prozesatu beharrik, baina komeni da **`correlationId` zure logetan gordetzea**: jakinarazpena DENAren trazekin gurutzatzeko aukera ematen du.

| Eremua | Deskribapena |
|--------|--------------|
| `message.type` | Beti `PERSON_PUSH_TO_ADMIN_REQ` |
| `message.correlationId` | Jakinarazpenaren identifikatzailea (`X-DENA-Message-Correlation-Id` goiburuarekin bat dator) |
| `message.interopRouteData` | Mezua igaro den DENAren osagaiak, bakoitzaren unearekin |
| `destinationAdmin` | Zure administrazioa (`id` eta `oid` DENAn) |
| `subjectPerson` | Jakinarazpenak aipatzen duen pertsona (`id` eta `oid`) |

### `payload.syncData`

| Eremua | Mota | Beharrezkoa | Deskribapena |
|--------|------|:-----------:|--------------|
| `personRef` | [PersonRef](../../../semantica-base/modelo/person-ref.md) | ✅ | Pertsonaren erreferentzia (`oid` eta `id`). **Hau da zure sisteman pertsona kokatzeko gakoa** |
| `syncEvent` | `String` | ✅ | **Zer aldaketa gertatu den**: `CREATED`, `UPDATED` edo `DELETED`. Egin beharreko ekintza zehazten du (ikus [Gertaeraka prozesatzea](#gertaeraka-prozesatzea)) |
| `createDate` | `Instant` (ISO 8601) | ❌ | Pertsona DENAn alta eman zeneko data |
| `lastUpdateDate` | `Instant` (ISO 8601) | ❌ | Jakinarazitako aldaketaren data. `DELETED` batean, ezabatze-data da |
| `personHashes` | [PersonHashes](../../modelo/push/person-hashes.md) | ❌ | Izenaren eta abizenen hash-ak. Baliteke ez etortzea |

### `payload.person`

Pertsonaren datu osoak bidalketaren unean. **Ez da `DELETED`-etan bidaltzen** (eremua ez da agertzen edo `null` dator): kasu horretan erabili `syncData.personRef`.

| Eremua | Mota | Deskribapena |
|--------|------|--------------|
| `oid` | `String` | Pertsonaren identifikatzailea DENAn. Egonkorra da: ez da inoiz aldatzen |
| `id` | `String` | Pertsonaren NANa/AIZ. Alda daiteke |
| `fullName.name` | `String` | Izena |
| `fullName.surname` | `String` | Lehen abizena |
| `fullName.surname2` | `String` | Bigarren abizena (baliteke ez etortzea) |
| `contactInfo` | `ContactInfo` | Kontaktu-datuak: `emailChannels`, `phoneChannels`, etab. (baliteke ez etortzea) |
| `lastChangeEvent` | `String` | Pertsonarentzat DENAn erregistratutako azken aldaketa mota |

`entityVersion`, `numericId`, `personLastUpdateAt` eta `trackingInfo` eremuak **DENAren barnekoak** dira. Zure administrazioak ez ikusi egin diezaieke.

!!! tip "OID vs ID: zein erabili gako gisa"

    Gorde pertsonak beren **`oid`**-aren arabera, ez `id`-aren arabera (NAN). NANa alda daiteke (adibidez, DNI bihurtzen den AIZ bat). Kasu horretan `UPDATED` bat jasoko duzu `id` **berriarekin** eta `oid` berarekin. DENAk ez du aurreko NANa bidaltzen: `id`-aren arabera indexatzen baduzu, ezin izango duzu pertsona aurkitu.

---

## Gertaeraka prozesatzea

| Gertaera | Esanahia | Zer egin behar du zure administrazioak |
|----------|----------|----------------------------------------|
| `CREATED` | Pertsona berri bat DENAn erregistratu da | Pertsonari alta eman `person`-eko datuekin. Jada badago, eguneratu (*upsert*) |
| `UPDATED` | Pertsonak bere datuak aldatu ditu (izena, kontaktua, NANa...) | Pertsona eguneratu, `oid`-aren arabera kokatuta. Ez badago, alta eman (*upsert*) |
| `DELETED` | Pertsonak bere DENA kontua ezabatu du | Pertsona ezabatutzat markatu edo DENArekiko lotura baja eman, harekin lotutako datuak gordeta. Jada ez badago, erantzun `200` hala ere |

!!! warning "DELETED gertaera: pertsonarekin lotutako datuak gorde"

    Administrazio batek `DELETED` gertaera bat jasotzen duenean, pertsonaren egoera eguneratu behar du bere sisteman, **jada DENAn eskuragarri ez dagoela** islatzeko. Horretarako, ezabatutzat markatu ahal izango du edo DENArekiko lotura-erregistroari baja eman.

    Hala ere, **gertaera honek ez du esan nahi administrazioak pertsona horrekin lotuta dituen datuak ezabatu edo aldatu behar direnik**, hala nola abisuak, espedienteak, erregistro historikoak edo bere sistemetako beste informazio propio bat.

    Datu horiek aldatu gabe geratu behar dute, administrazioak berak kudeatzen duen informazioaren parte direlako eta haien kontserbazioa pertsona DENAn egotearen independentea delako.

---

## Erantzuna (Response)

Zure administrazioak emaitza **HTTP egoera-kodearen bidez soilik** adierazten du:

- **`2xx`** (normalean `200 OK`): jakinarazpena behar bezala prozesatu da. **Ez da gorputzik behar.**
- **`401` / `403`**: tokena baliogabea da, iraungita dago edo ez du baimenik. DENAk errore gisa hartzen du eta bidalketa berriro saiatuko du, baina huts egiten jarraituko du segurtasun-konfigurazioa zuzendu arte (ikus [Autentifikazioa](#autentifikazioa)).
- **Beste edozein kode**: DENAk errore gisa hartzen du eta **bidalketa berriro saiatuko du**.

!!! info "DENAk HTTP kodea baino ez du irakurtzen, ez erantzunaren gorputza"

    DENAk emaitza **HTTP kodetik soilik** interpretatzen du. Erantzunaren gorputza ez da prozesatzen (gehienez ere logean erregistratzen da).

    Itzuli emaitza errealari **fidela** den kodea: ez itzuli `200` prozesaketak huts egin badu, edo DENAk sinkronizatutzat joko du sinkronizatuta ez dagoen pertsona bat.

    Ez erabili `4xx` bat benetan erroreak ez diren kasuetarako ere (adibidez, jada ez duzun pertsona baten `DELETED` bat): DENAk alferrik saiatuko luke berriro. Erantzun `200`.

Gorputz bat itzuli nahi baduzu (aukerakoa), DENAren elkarreragingarritasun-erantzunaren formatua erabil dezakezu, `correlationId` berarekin eta `PERSON_PUSH_TO_ADMIN_RESP` motarekin:

```json
{
  "code": "OK",
  "context": {
    "message": {
      "type": "PERSON_PUSH_TO_ADMIN_RESP",
      "correlationId": "DA4AC598-222C-4D25-A010-21E554C68575",
      "interopRouteData": [
        { "denaComponentId": "DENA_CORE", "timestamp": "2026-12-11T10:25:40.093990400Z" },
        { "denaComponentId": "DENA_PERSON_ADMIN_SYNC", "timestamp": "2026-12-11T10:25:40.094Z" },
        { "denaComponentId": "DENA_ADMIN_CONNECTOR", "timestamp": "2026-12-11T10:25:40.602Z" },
        { "denaComponentId": "ADMIN", "timestamp": "2026-12-11T10:25:40.699Z" }
      ]
    },
    "subjectPerson": {
      "id": "99949992L",
      "oid": "50F3FADF-76AD-41E1-BD19-551B9C7E2911"
    }
  }
}
```

---

## Berriro saiatzeak eta denborak

| Alderdia | Portaera |
|----------|----------|
| Saiakera bakoitzeko itxaron-denbora | 10 segundo |
| Berehalako saiakerak | Gehienez 3 HTTP saiakera jarraian, artean 1 eta 5 segundo bitarteko itxaronaldiekin |
| Geroko saiakerak | Huts egiten jarraitzen badu, DENAk berriro saiatzen da prozesu periodikoaren hurrengo exekuzioetan |
| Gehienezkoa | 5 prozesatze. Horren ondoren, jakinarazpena errorean geratzen da (`SYNCED_ERROR_TOO_MANY_ATTEMPTS`) eta **ez da automatikoki berriro bidaltzen** |

**Erantzun ahalik eta azkarren, beti 10 segundotik behera.** Zure prozesua garestia bada, gorde jakinarazpena, erantzun `200` eta prozesatu geroago.

---

## Autentifikazioa

DENA honela autentifika daiteke zure administrazioaren aurrean:

- **OAuth2** (*client credentials*): `Authorization: Bearer <access_token>`. DENAk tokena automatikoki lortzen du.
- **Bearer** token finko batekin: `Authorization: Bearer <token>`.
- **Basic**: `Authorization: Basic <kredentzialak>`.

Mekanismoa eta kredentzialak DENAn konfiguratzen dira zure administrazioarentzat. Ikus [Autentifikazioa](../../../../autenticacion/core-dena-administracion/index.md) atala.

---

## HTTP kodeak

| Kodea | Noiz itzuli | Ondorioa DENAn |
|-------|-------------|----------------|
| `200` | Jakinarazpena prozesatu da (egiteko ezer ez zegoenean ere) | Sinkronizatuta |
| `400` | Gorputz gaizki osatua edo baliogabea | Errorea, berriro saiatzen da |
| `401` / `403` | Token baliogabea edo baimenik ez | Errorea, berriro saiatzen da |
| `500` / `503` | Barne-errorea edo zerbitzua ez dago erabilgarri | Errorea, berriro saiatzen da |

---

## Administrazioarentzako inplementazio-egiaztapena

1. **`POST` endpoint bat erakutsi** DENAn konfiguratutako URLan, `application/json` onartuz.
2. **`payload.syncData.syncEvent` irakurri** ekintza erabakitzeko (`CREATED`, `UPDATED` edo `DELETED`).
3. **Pertsona `payload.syncData.personRef.oid`-aren arabera kokatu**, inoiz ez NANaren arabera.
4. **Aldaketa gertaeraren arabera aplikatu** (*upsert* `CREATED` eta `UPDATED`-en).
5. **`DELETED`-en**, pertsona ezabatutzat markatu edo DENArekiko lotura baja eman eta utzi bere SRMDak bidaltzeari, harekin lotutako datuak gordeta. Gogoratu `person` ez dela bidaltzen.
6. **`2xx` erantzun** ondo prozesatu bada bakarrik, eta 10 segundo baino gutxiagoan.
7. **`correlationId` erregistratu** zure logetan diagnostikoa errazteko.

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
