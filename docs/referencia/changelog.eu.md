# :material-history: Changelog

DENA dokumentazioaren bertsio-historia.

---

## v0.5.41 <small>— 2026-12-18</small> { #v0541 }

!!! success "Oraingoa"

**Administrazioentzako login-endpoint bakar berria, `coldStart` eremua Data-Retrieve-n eta `participatingOrgUnits` eremu komun gisa.**

Data-Retrieve:

- :material-plus: `semantica/data-retrieve/data/campos-comunes.md` — **`participatingOrgUnits`**: objektu guztien eremu komun bihurtzen da. Dokumentatuta daude bere eremuak (`orgUnit`, `role`), rolak (`RESPONSIBLE`, `MANAGING`, `INFORMER`, `SOLVER`, `OTHER`) eta DENAk unitate bakarra behar duenean zerrendako lehenengoa hartzen duela
- :material-refresh: `campos-comunes.md` — **`originAdmin`**: datua zein administraziorena den identifikatzen du; nahikoa da `id`, `dir3Id` edo `oid` eremuetako bat. DENAk `originAdmin` eta `aboutPerson` osatzen ditu informatu gabe datozenean
- :material-plus: `endpoint-data-retrieve.md` — **`payload.coldStart`**: `true`, datu-mota horren berreskuratzea administrazioak bidalitako SRMD batek ez, coldstart SRMD erregistro batek eragiten duenean ([hasiera hotza](../arquitectura/configuracion.md))
- :material-refresh: `endpoint-data-retrieve.md` eta `index.md` — **Eskaera**: konektoreak bidaltzen dituen eremu guztiak dokumentatuta, `context` eta `payload` artean banatuta (`message.type`, `originAdmin` `dena_connector` balioarekin, `clientInstallment`, `dataOriginInstanceId`, `page`). `payload`-aren `DN00DataRetrieveRequest` klasea dokumentatuta
- :material-refresh: `endpoint-data-retrieve.md` eta `index.md` — **Erantzuna**: `itemsPagingContext` (`totalItemsCount`, `startPosition`); DENAk errore gisa hartzen du `200` ez den edozein HTTP kode eta ez du bere gorputza irakurtzen; erregistratu gabeko pertsonari ere `200` eta `dataItems: []` erantzuten zaio (inoiz ez `404`); oharra `coldStart`-aren arabera; errore-adibidea `SERVER_ERR`-ekin; `code` informatiboa da
- :material-refresh: `endpoint-data-retrieve.md` — **Autentifikazioa**: konektoreak administraziora deitzeko erabiltzen dituen mekanismoak (OAuth2, Bearer, Basic, API key)
- :material-refresh: `endpoint-data-retrieve.md` — **Denborak**: 10 s baino gutxiagoan erantzun; DENAk 10 s itxaroten du saiakera bakoitzeko, 30 s guztira, eta 3 aldiz arte errepikatzen du `500`, `502`, `503`, `504`, `408`, `425`, `429` eta timeout-ekin
- :material-bug: Adibideetan `originRef` kendu da `service` eta `procedure` eremuetatik (ez dago jada ereduan)
- :material-bug: `index.md`: `denaComponentId` `DENA_ADMIN` → `ADMIN`; HTTP kodeen taula endpointaren orriarekin lerrokatuta

Autentifikazioa:

- :material-plus: `autenticacion/administracion-core-dena/index.md` — **Login-endpoint bakarra**: `POST /admin-client/idb/api/interop/idb/auth/openid-connect/token` (OAuth2 `client_credentials`), bera administrazio eta ingurune guztietarako. Keycloak-i zuzenean deitu beharrean erabiltzen da
- :material-refresh: `administracion-core-dena/index.md` — erroreen formatua (`message`, `code`, `path`, `timestamp`; `1002` derrigorrezko eremua falta da, `1004` `grant_type` baliogabea), ez da refresh tokenik itzultzen, eta adibide osoak tokena lortzen du Metadata-Sync-era deitu aurretik
- :material-refresh: `seguridad/index.md` (3. fluxua) eta `guia-inicio/ejemplo-end-to-end.md` login-endpoint berrira eguneratuta

End-to-end adibidea (`guia-inicio/ejemplo-end-to-end.md`):

- :material-bug: Metadata-Sync-en URLa zuzenduta: `/sync/api/admin/interop/sync/metadata`
- :material-bug: Data-Retrieve-ren eskaera eta erantzuna endpointaren orriarekin lerrokatuta (`destinationAdmin`, `ADMINISTRATIVE_RECORD`, `payload`, `data.type`, `recordData`); egiaztapen-zerrenda 10 s-ko erantzun-denborarekin
- :material-plus: DENAri egindako deietan derrigorrezkoak diren segurtasun-goiburuei buruzko oharra

Inguruneak eta URLak:

- :material-plus: `guia-inicio/entornos.md` — PRE (Internet eta Euskalsarea) eta PRO (Euskalsarea bakarrik) inguruneen oinarri-URLak biltzen dituen orri berria, eta sarrera Lehen Urratsak menuan
- :material-refresh: `administracion-core-dena/index.md`, `ejemplo-end-to-end.md`, `endpoint-sync-metadata.md` eta `matriz-compatibilidad.md` — URL finkoak `${BASE_URL}` bihurtzen dira, "Inguruneak eta URLak" orrira bideratzen duen ohar batekin

JSON Schema:

- :material-plus: `adjuntos/json-schema.md` — estandarraren bertsioari buruzko oharra (draft 2020-12)

Bertsioak:

- :material-refresh: `dena-common-api`, `dena-common-interop-api`, `dena-common-data-api` eta `dena-interop-common-data-test` kodeetarako estekak `PUBLIC-v0.5.41` etiketara eguneratuta

---

## v0.5.30 <small>— 2026-12-02</small> { #v0530 }

**Pertsonaren semantika osoa (`PERSON_DATA`), Garapen-assetak orri berria eta Person Push-en kontratua zuzenduta.**

Pertsonaren semantika (`semantica/data-retrieve/data/persona.md`, ES/EN/EU):

- :material-plus: **Datuaren esparrua (`scope`)**: atal berria lau balio baliodunekin (`WHEN_INDIVIDUAL`, `WHEN_SELF_EMPLOYED`, `WHEN_THIRD_PARTY_EMPLOYED`, `WHEN_PUBLIC_SERVANT`), bakoitza noiz aplikatzen den eta `WHEN_` aurrizkia derrigorrezkoa dela ohartaraziz
- :material-plus: **`ContactInfo`-ren egitura**: `contactData.dataItems[].data`-ren edukia dokumentatuta, lehen xehetasunik ez zuena:
    - email kanala (`addr`, `default`, `private`, `usage`, `usageDetails`)
    - telefono kanala (`number`, `extension`, `type`, `default`, `private`, `usage`, `usageDetails`)
    - posta-helbidea (`geoPosition`): testu librea, banaketa geografikoa katalogoko `name` eta `oid`-ekin, eskailera, solairua eta atea, jarraibide eleanitzak
    - koordenatuak (`position2D`): `ETRS89`, `GOOGLE` eta `ED50`-en baliokidetza EPSG kodearekin eta `x` eta `y` nola irakurri
    - hizkuntza hobetsia eta `private` marka, kontaktu- eta kanal-mailan
- :material-plus: **Banku-datuak (`bankAccountData`)**: argitu da `data` zuzenean IBANa dela (r01f `FinantialIDs.BankAccountID` mota)
- :material-refresh: **`lastChangedAt`**: azaldu da DENA-COREk nola erabiltzen duen datua NEW, UPDATED edo UNCHANGED gisa erakusteko, eta UTCn joan behar duela
- :material-refresh: **JSON adibidea**: `DN99DENATestMockObjFactoryForPersonData` mock factory-ak eraikitzen duen objektu errealarekin ordezkatuta, email batekin, bi telefonorekin, hizkuntza hobetsiarekin eta helbide osoarekin. *Nola irakurri adibidea* atala gehituta eta adibide minimoa kenduta

Garapen-assetak orri berria:

- :material-plus: `assets/desarrollo.md` — **Garapen-assetak**: DENAren Java liburutegi publikoen oinarrizko eskuliburua, bakoitza zer den eta zertarako erabiltzen den (ES/EN/EU):
    - `dena-common-api`: oinarrizko eredua, mezuen `context`-a eta erreferentziak
    - `dena-common-interop-api`: interop mezuen egitura komuna
    - `dena-common-data-api`: Data-Retrieve-rako datu-moten katalogoa
    - `dena-interop-common-data-test`: testetarako mock factory-ak
    - r01f (Fabric): oinarrizko frameworka, mota komunak eta JSON serializazioa
- :material-plus: Laburpen-taula, liburutegien arteko mendekotasun-diagrama, nola lortu (GitHub eta EJIEren Maven biltegi publikoa) eta bakoitzaren Maven mendekotasuna barne

Endpoint Person Push to Admin (`semantica/person-sync/endpoints/push/endpoint-person-push-to-admin.md`, ES/EN/EU):

- :material-bug: **Eskaeraren gorputza**: administrazioak benetan jasotzen duen mezura zuzenduta (`DN00PersonInteropPushToAdminNotificationMessage`): `context` + `payload`, `syncData` eta `person`-ekin. `dataOriginConfigForDataTypeInAdmin` + `notification` formatua kenduta, DENAren barne-mezu bat baita. Adibidea sandboxeko benetako batekin ordezkatuta
- :material-bug: **`person`**: izena eta abizenak `fullName` barruan (`name`, `surname`, `surname2`); argitu da `person` ez dela `DELETED`-etan bidaltzen eta zein eremu diren DENAren barnekoak (`entityVersion`, `numericId`, `personLastUpdateAt`, `trackingInfo`)
- :material-bug: **Gertaerak**: `CREATED`, `UPDATED` eta `DELETED` bakarrik. `ID_CHANGED` kenduta: NAN-aldaketa bat `UPDATED` gisa iristen da, `id` berriarekin eta `oid` berarekin
- :material-bug: **`personHashes`**: aukerako bihurtu da (baliteke ez etortzea)
- :material-bug: **Erantzuna**: `2xx` bat bakarrik da arrakasta; beste edozein kode, `4xx`-ak barne, berriro saiatzen da. `404` kenduta kodeen taulatik eta `{ error, message }` errore-gorputza, benetako `PERSON_PUSH_TO_ADMIN_RESP` erantzunarekin ordezkatuta. `401` / `403`-ren azalpena gehituta
- :material-plus: **Atal berriak**: *Noiz bidaltzen da?* (gertaerak, `person-sync` konfiguratuta duten administrazioak, bidalketa asinkronoa), *Goiburuak* (`Authorization`, `X-DENA-*`, `Content-Digest`) eta *Berriro saiatzeak eta denborak* (10 s saiakera bakoitzeko, gehienez 3 HTTP saiakera, gehienez 5 prozesatze)
- :material-refresh: **Autentifikazioa**: onartutako mekanismoak (OAuth2, Bearer eta Basic). Egiaztapen-zerrenda eguneratuta: 10 s baino gutxiagoan erantzun (lehen 30 s) eta `correlationId` erregistratu

Bertsioak:

- :material-refresh: `dena-common-api`, `dena-common-interop-api`, `dena-common-data-api` eta `dena-interop-common-data-test`-en kode-estekak `PUBLIC-v0.5.30` tagera eguneratuta
- :material-download: `assets/index.md` — Admin Proxy Person-Sync-en deskarga-esteka [`v0.5.30`](https://github.com/DENA-Euskadi/dena-admin-proxy-person-sync-rest/releases/tag/v0.5.30) release-ra eguneratuta

---

## v0.5.25 <small>— 2026-11-27</small> { #v0525 }

**Admin Proxy Person-Sync-en instalazio- eta funtzionamendu-gida berria.**

- :material-plus: `assets/index.md` — **Admin Proxy Person-Sync**: oinarrizko kontzeptuak, hasiera azkarra, instalazioa (`.jar` / `.war` Tomcat 11-n), konfigurazioa, `/reload`, ohiko arazoak eta Push eta Pull-en funtzionamendua (ES/EN/EU)
- :material-download: [`v0.5.25`](https://github.com/DENA-Euskadi/dena-admin-proxy-person-sync-rest/releases/tag/v0.5.25) release-rako deskarga-esteka (`denaInteropAdminProxyPersonSyncREST-<version>.jar` / `.war`)

---

## v0.5.20 <small>— 2026-11-13</small> { #v0520 }

**0.5.20 kodearen aurkako dokumentazio-ikuskaritza sakona: ID zuzenketak, sandbox adibide errealak, eredu berriak eta semantikaren berrikuspen osoa.**

Dokumentatutako datu mota berriak:

- :material-plus: `semantica/data-retrieve/data/beneficio-economico.md` — **Prestazioa** (`ECONOMIC_BENEFIT`): laguntzak, diru-laguntzak eta prestazio ekonomikoak (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/credencial-persona.md` — **Pertsonaren egiaztagiria** (`PERSON_CREDENTIAL` · `PERSON_CREDENTIAL_FOR_BASQUE_LANGUAGE_DEGREE`): txartelak, titulazioak eta hizkuntza-profilak (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/datos-medicos.md` — **Datu medikoak** (`PERSON_MEDICAL_DATA`): BGPD kategoria berezia (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/libro-registro.md` — **Erregistro liburua** (`ADMINISTRATIVE_LEDGER`): sarrera/irteera erregistro-idazpenak. `registro-oficial` mota zaharkituaren ordezkoa (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/matricula.md` — **Matrikula** (`PERSON_ENROLLMENT` · `PERSON_ACADEMIC_ENROLLMENT`): matrikulak eta matrikula akademikoak (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/registro-persona.md` — **Pertsona erregistroa** (`ADMINISTRATIVE_PERSON_REGISTER` · `…FOR_HOUSING_PEV` · `…FOR_LAST_WILL` · `…FOR_REVISION_PEV`): PEV erregistroak, azken borondateak eta berrikuspenak (ES/EN/EU)

Ereduaren eta APIaren eguneratzeak (0.5.20 kodearekin lerrokatuta):

- :material-bug: `semantica/data-retrieve/`: `context.dataType.id` DataType ID guztiak zuzendu switch/match, tauletan eta adibideetan — camelCase marshallTypeId (`scheduleItem`) → SCREAMING_SNAKE_CASE enum izen (`SCHEDULE`), DENA-k bidaltzen duen balio erreala. Eragindakoak: `snippets-codigo` (Java/C#/Python/Node.js/PHP), `guia-implementacion`, `endpoint-data-retrieve`, `operativas/data-retrieve` eta `referencia/matriz-compatibilidad`
- :material-bug: `serviceNameByLanguage` → `nameByLanguage` (eremu erreala `DN00AdmistrativeService`-n)
- :material-bug: Hitzorduen mota eremua: `"type": "IN_PERSON_APPOINTMENT"` → `"typeSchedule"`
- :material-bug: Java snippet `UrlCollection.create().addItems(...)` (existitzen ez den metodoa) patroi zuzenez ordezkatu
- :material-bug: Mezu mota `PERSON_FETCH_DATA` → `CLIENT_RETRIEVE_REQ/RESP`
- :material-bug: `ADMIN_NOTICE` → `ADMINISTRATIVE_NOTICE`; `RECORDS` → `ADMINISTRATIVE_RECORD` hainbat fitxategitan
- :material-plus: `semantica/semantica-base/http-headers.md` + `autenticacion/administracion-core-dena/`: **`X-DENA-ORG-ADMIN-ID`** goiburua **nahitaezko** gisa dokumentatua DENA-rako administrazioen eskaera guztietan — administrazioaren IFZ/IFK eduki behar du (`context.originAdmin.id`-ren balio bera); nahitaezko goiburuen taulan gehitua, azalpen-atal berezia eta bash scripta eguneratua
- :material-bug: Digest algoritmoaren deskribapena zuzenduta — `X-DENA-Data-Digest` = SHA-256(**timestamp + correlationId + body**); Base64 kodeketa; `SHA-256=:{base64}:` formatua
- :material-refresh: `data-type-ref.md`: kanpoko administrazioentzat berridatzia — SCREAMING_SNAKE_CASE ID kanpokoak
- :material-refresh: `message-types.md`: `DN00InteropMessageType` enum-eko 26 mota guztiak (`_REQ`/`_RESP` bikoteak)
- :material-refresh: `endpoint-sync-metadata.md`: URLa zuzendu `https://api-batera.pre.dena.eus/sync/api/admin/interop/sync/metadata`-ra; sandbox adibide errealak
- :material-plus: Sandbox log adibide errealak `data-retrieve`, `metadata-sync` eta `person-sync`-en integratuta
- :material-bug: Mermaid `click` URL guztiak zuzendu MkDocs URL-erlatibo ebazpenerako
- :material-bug: Laguntza eta Erreferentzia atala berrikusita: DataType IDs, eremu izenak eta bertsio adibideak zuzendu
- :material-translate: Aldaketa guztiak ES, EN eta EU-n islatuta

---

## v0.5.4 <small>— 2026-10-20</small> { #v054 }

**Data-Retrieve datu-moten fitxetan eremu komunak (heredatutakoak) nabarmentzea.**

Eguneraketak:

- :material-refresh: Data-Retrieve-ren datu-moten fitxa nagusi guztiek (hitzordua, espedientea, jakinarazpena, erregistro ofiziala, ordainketa, pertsona) `DN00DENADataExchangedObjectBase`-tik heredatutako eremu **komunak** (`oid`, `id`, `lastChangedAt`, `urls`) <span class="field-badge--common">komuna</span> DENA-berde intsigniarekin markatzen dituzte atributuen taulan
- :material-plus: Fitxa bakoitzaren JSON adibideek eremu komunen lerroak nabarmentzen dituzte (DENA berdez) eta kode-blokearen azpian azalpen-leienda bat gehitzen dute, [campos-comunes.md](../semantica/data-retrieve/data/campos-comunes.md) erreferentziarekin
- :material-bug: `lastChangedAt` nahitaezko eremua (lehen falta zena) gehitu zaie atributuen taulari eta mota bakoitzaren JSON adibide guztiei; DENA-COREk UIan NEW/UPDATED/UNCHANGED egoera kalkulatzeko erabiltzen duen eremua da
- :material-refresh: Fitxa bakoitzaren "heredatutako eremuak" erreferentzia osatu da `lastChangedAt` sartzeko
- :material-translate: Aldaketa guztiak ES, EN eta EU-n islatuta

---

## v0.5.3 <small>— 2026-10-19</small> { #v053 }

**Zerbitzuen Swagger/OpenAPI argitaratzea eta REST mezuen JSON Schema eguneratzea.**

Eduki berria:

- :material-plus: `operativas/metadata-sync.md`: "API interaktiboa (Swagger)" atal berria **admin-sync-rest** zerbitzuaren Swagger UIra estekatzen duena PRE ingurunean ([`/sync/swagger-ui`](https://api-batera.pre.dena.eus/sync/swagger-ui/index.html)) eta bere OpenAPI espezifikaziora (`/sync/v3/api-docs`)
- :material-plus: `operativas/person-sync.md`: "API interaktiboa (Swagger)" atal berria **person-admin-sync-rest** ([`/person-sync/swagger-ui`](https://api-batera.pre.dena.eus/person-sync/swagger-ui/index.html)) eta **person-admin-rest** ([`/person/swagger-ui`](https://api-batera.pre.dena.eus/person/swagger-ui/index.html)) zerbitzuen Swagger UIetara estekatzen duena PRE ingurunean

- :material-plus: **Tresnak → Swagger Baliabideak** orri berria (`adjuntos/swagger.md`), hiru zerbitzuen Swagger UIetarako (PRE) eta OpenAPI JSON espezifikazioetarako estekak biltzen dituena
- :material-plus: **Pertsonen Kontsulta** endpoint orri berriak (`semantica/person-sync/endpoints/query/`): Fetch (`/person/api/admin/persons/{oid}` eta `/byId/{id}`), Head (`.../{oid}:head` eta `.../byId/{id}:head`) eta Search (`/person/api/admin/persons`), `person-admin-rest` zerbitzuaren benetako request/response-arekin; Pull *on-line* modua da (denbora errealeko REST kontsulta). `person-sync/index.md`-tik eta nav-etik estekatuak

Eguneratzeak:

- :material-refresh: Operatibak (Data-Retrieve, Metadata-Sync, Person-Sync): **Baliabide eskuragarriak** atal homogeneoa, Swagger UI (aplikagarria denean), JSON Schema eta Postman Baliabideak estekatzen dituena; Data-Retrieve-n argitzen da endpoint-a administrazioak inplementatzen duela (DENAren Swagger-ik gabe)
- :material-refresh: `adjuntos/json-schema.md`: JSON Schema orain PRE URLaren bidez erreferentziatzen da (`/jsonschema-utils/json-schema`, `download=true`/`false`-rekin) fitxategi lokal baten ordez; `docs/adjuntos/json-schema/dena-rest-messages.schema.json` fitxategia ezabatua
- :material-refresh: `referencia/faq.md`: Swagger/OpenAPIari buruzko galderak orain zerbitzu bakoitzaren Swagger UI argitaratuetara estekatzen du zuzenean, "argitaratze-prozesuan" zeudela adierazi beharrean
- :material-translate: Aldaketa guztiak ES, EN eta EUn islatuta; erreferentziako ingurunea **PRE**

---

## v0.5.2 <small>— 2026-09-29</small> { #v052 }

**Dokumentazioa DENA API komunaren 0.4.16 kode-berrikuspenarekin sinkronizatuta.**

Eduki berria:

- :material-plus: `arquitectura/arquitectura-servicios.md`: bezeroaren REST proxy oinarria (`DN00ClientAPIRESTServiceProxyBase`) eta CORE proxyen marka-interfazea (`DN00IsDENACOREServiceProxy`) dokumentatuta, haien portaerarekin (JSON marshalling, birsaiakera konfiguragarriak)
- :material-plus: Security context-aren erabiltzaile-ereduaren orri berria (`seguridad/modelo-usuarios.md`): administrazioaren sistema-erabiltzaile berria (`DN00DENAAdminSystemUser`) dokumentatuta, pertsona- eta kudeaketa-erabiltzaileekin batera

Zuzenketak 0.4.16 kodearen aurrean:

- :material-refresh: Refs eredua (object-ref, person-ref, org-admin-ref, data-type-ref): benetako eremuak `oid`/`id`/`dir3Id`; existitzen ez ziren eremuak kenduta (`objectOid`, `createTS`, `lastUpdateTS`, `deleteTS`, `url`, `personId`, `orgId`, `officialId`)
- :material-refresh: Interop message eredua: benetako egitura `context` + `protocol` + `payload`; `context.message.{type,correlationId,interopRouteData}`; `flowDirection` eratorria; sinplifikazioa (`__DN00IsInteropMessagePayload` kenduta)
- :material-refresh: Data-retrieve datu-eredua: `originAdmin`/`aboutPerson` (lehen `*Ref`), `lastChangedAt` gehituta
- :material-refresh: Oinarrizko semantika: `status` (code/errorId/details), `consentOid`, `sync-types` (`DN00SyncMetaDataFromAdminToCOREItem`), http-headers eta language-texts kodearekin lerrokatuta
- :material-refresh: Kode-estekak eta JSON adibideak (ES/EN/EU) benetako eredura eguneratuta
- :material-refresh: `semantica/data-retrieve/data/pago.md`: "Formatuaren eskema (`schema`)" atala gehituta, onartutako 14 formatuekin eta DC balidazioa inplementatu gabe dagoen oharrarekin
- :material-refresh: `semantica/data-retrieve/data/persona.md`: adibideko `entity` `CAIXESBB`-ra zuzenduta (baliozko BIC)
- :material-refresh: `semantica/data-retrieve/data/notificacion.md`: `type` eremua argituta (enum `OFFICIAL_NOTICE`/`COMMUNICATION`, `DN00AdministrativeNoticeType`) `administrativeNotice` diskriminatzaile polimorfikoaren aldean
- :material-refresh: `semantica/semantica-base/modelo/data-type-ref.md`: `dataType`-ren azalpena administrazioentzat berridatzita — hiru zatiak bereizita (`id`=`DN00DataTypeID`, `oid`=`DN00DataTypeOID`, `DN00DataTypeRef` edukiontzia) `DN00DataTypeEnum` katalogoaren aldean, `dataType.id` irakurtzea nahikoa dela argi utziz
- :material-refresh: `dataType`-ren `oid`-ak `id` balioa errepikatzen zuen JSON adibideak zuzenduta (orain adibidezko GUID bat), nahasmena saihestuz

Edukiaren zuzenketak (adibideak 0.4.16 kodearen aurka eremuz eremu egiaztatuta):

- :material-bug: `pago.md`: helbideratzearen maiztasun-enum-aren balioak benetakoetara zuzenduta (`DAILY`/`WEEKLY`/`MONTHLY`/`QUARTERLY`/`YEARLY`, `r01f.types.datetime.TimeFrequency`); existitzen ez ziren balioak kenduta (`BIWEEKLY`/`BIMONTHLY`/`BIANNUAL`/`ANNUAL`)
- :material-bug: `person-sync` (person-hashes, endpoint-person-push-to-admin): `allNamesHash` eremua → `fullNameHash` (`DN00PersonHashes`)
- :material-bug: `metadata-sync` (endpoint-sync-metadata): mezu mota `ADMIN_SYNC_METADATA` → `ADMIN_SRMD_SYNC_REQ`/`ADMIN_SRMD_SYNC_RESP` (`DN00InteropMessageType`)
- :material-bug: `fromDataOrigin` eremua → `fromDataOriginInstance` SRMD adibideetan (`DN00SyncMetaDataFromAdminToCOREItem`): metadata-sync, end-to-end adibidea, arkitektura, kode-adibideak, autentifikazioa
- :material-bug: `denaComponentId` existitzen ez ziren balioekin (`apiGateway`, `DENA_POSTMAN`, `DENA_INTEROP_ADMIN_SYNC`) `DN00InteropComponent` enum-aren benetako balioetara zuzenduta (`CLIENT_INSTALLMENT`/`DENA_CORE`/`DENA_ADMIN_CONNECTOR`/`ADMIN`) data-retrieve, metadata-sync eta person-sync endpoint-etan
- :material-bug: `endpoint-person-push-to-admin.md`: push-aren eredua benetako egiturara berridatzita (`DN00PersonSyncPushToAdminFromCOREToConnectorInternalSide` → `notification` `syncData` eta `person`-ekin); interop envelope-a eta `PERSON_PUSH_TO_ADMIN` mota (0.4.16-n existitzen ez dena) kenduta; erantzuna HTTP kodearen bidez deskribatuta `DN01PersonPushToAdminJobProcessor`-en arabera
- :material-plus: Datu mota bakoitzaren fitxak (espedientea, jakinarazpena, erregistro ofiziala, ordainketa, hitzordua, pertsona) bere goiburuan dagokion Mota ID (DataTypeID) erakusten du orain, `DN00DataTypeEnum` enum-aren balioarekin

Egiaztapena:

- :material-check-all: Kode iturburuko 92 estekak (`{% raw %}{{ repos.*_blob }}{% endraw %}`) mirror publikoen `PUBLIC-v0.4.16` tag-aren aurka egiaztatuta: guztiek zuzen ebazten dute
- :material-check-all: Semantika, endpoint, metadata-sync eta person-sync orri guztietako JSON/Java adibideak eta taulak 0.4.16 benetako klaseen aurka eremuz eremu kontrastatuta
- :material-bug: `endpoint-sync-metadata.md` (SRMD): eskaeraren `payload` items-en **array** zuzena da (`Collection<DN00SyncMetaDataFromAdminToCOREItem>`); `payload.items` bilgarria kenduta. Erantzuna: `code`/`errorId`/`details` erro-mailan eta `payload` = `DN00SyncMetaDataFromAdminCOREProcessingInfo` zuzenean (transactionOid/receivedItemsCount/processedOK/processedNOK), `processingInfo` bilgarririk gabe
- :material-bug: Kode-adibideak RETRIEVE formatu errealera lerrokatuta (snippets-codigo 5 lengoaietan, guia-implementacion, ejemplos-codigo, ejemplo-end-to-end, operativas/data-retrieve, troubleshooting, errores-troubleshooting): eskaera `context`-ekin (`subjectPerson`/`dataType`/`destinationAdmin`) eta erantzuna `dataItems[].data`-rekin
- :material-bug: `endpoint-data-retrieve.md` (RETRIEVE): eskaera konektoreak administraziora bidaltzen duen benetako formatura berridatzita — `context` `subjectPerson`, `dataType` eta `destinationAdmin`-ekin (`DN01ConnectorRequestSerializer`-en eta demo1 konektorearen aurka egiaztatuta, `local/develop`) — interop bilgarri osoaren ordez. Argituta DENAk **ez duela bidea ezartzen**: administrazioak konfiguratzen duen URLera bidaltzen du (oinarrizko konektoreak `/api/connector/retrieveData`-n erakusten du erreferentzia gisa). Erantzuna ere zuzenduta (`DN00DataRetrieveResponseFromAdmin`): `dataItems`-eko elementu bakoitzak objektua `data` eremu batean biltzen du, `proposedScheduleItems` eta `itemsPagingContext`-ekin

Itzulpenak:

- :material-translate: EN eta EU-ra itzuli dira ES-en soilik zeuden orriak (arquitectura-servicios, configuracion, tipos-dato-base, data-retrieve/index)

HTTP goiburuen eta deien berrikuspena (traffic-flow-aren eta demo1 konektorearen aurka egiaztatuta, `local/develop`):

- :material-bug: `http-headers`: digest-en deskribapena zuzenduta `DN01HashService`/`DN00InteropHeaders`-en aurka — `Content-Digest` = **body-aren soilik** SHA-256; `X-DENA-Data-Digest` = `X-DENA-This-TimeStamp + X-DENA-Message-Correlation-Id + body`-ren SHA-256; balioaren benetako formatua `SHA-256=:<base64>:`; timestamp-ak milisegundotan
- :material-minus: `http-headers`: `If-Modified-Since` goiburua kenduta (dokumentatua baina kodean existitzen ez dena)
- :material-plus: `http-headers`: traffic-flow-aren nahitaezko goiburuen oharra gehituta (HTTP 400 falta badira; HTTP 401 digest-a bat ez badator)
- :material-refresh: Person-Sync: aurrez sortutako Pull endpoint orriak gehituta (mota eta orduaren arabera, eta OIDaren arabera); Push endpoint-a berridatzita (bide finkorik gabe: DENAk konfiguratutako URLera bidaltzen du) gertaeraka prozesatzeko gidarekin (`CREATED`/`UPDATED`/`ID_CHANGED`/`DELETED`, `DELETED`-en lotutako datuak ezabatzeko gomendioa barne) eta HTTP kodearen araberako erantzunarekin; bespoke deskarga-bidea zuzenduta (`.../bespokes/{jobOid}/asset`)
- :material-bug: Endpoint-en bideak lerrokatuta: administrazioak inplementatzen dituen endpoint-ek (Data-Retrieve, Person Push) admin-ak konfiguratzen duen URLa erabiltzen dute (bideak adibide gisa); metadata-sync = `/api/admin/interop/sync/metadata`; existitzen ez diren bideak kenduta (`/api/person-push`, `/syncMetadata`, `/persons/export`) faq, matriz-compatibilidad eta metadata-sync diagrametan
- :material-check-all: Kodearen aurka eremuz eremu egiaztatuta data-retrieve-ren 8 datu-motak eta beren egoera-enum-ak (record/notice/register/payment/directDebit, contactType, schedulePriority) eta SRMD eredua (`DN00SyncMetaDataFromAdminToCOREItem`, `DN00SyncMetaDataFromAdminCOREProcessingInfo`): lerrokatuta

Eduki berria (dokumentuak eta erreferentziako arkitekturak):

- :material-plus: **Tresnak → Dokumentuak (PDF)** atal berria (`adjuntos/documentos.md`) erreferentziako PDF deskargagarriekin (DENA-Architecture, DENA-CORE Services for Admins, DENA-CORE Services for Client App)
- :material-plus: **Arkitektura → Erreferentziako Arkitekturak** orri berria (`arquitectura/arquitecturas-referencia.md`), administrazioen PDFaren integrazio-atalari leiala (Person Sync, SRMD bidalketa Apache NiFi + Kafka-rekin, eta data-retrieve DB view-ekin), dokumentutik ateratako diagrama ofizialarekin

PDFtik ateratako eduki-hobekuntzak (0.4.16 kodearen aurka egiaztatuta):

- :material-plus: `metadata-sync/index.md`: "Nola detektatu aldaketak zure administrazioan" atala gehituta (zer+noiz eredua, adibidezko DB taula eta SQL `COALESCE(LAST_UPDATED_AT, CREATED_AT)`-rekin)
- :material-plus: `data-retrieve/data/campos-comunes.md`: `lastChangedAt`-en garrantzia indartuta (zergatik den kritikoa DENA-APPren UIko berri/eguneratu egoerarako)
- :material-plus: `data-retrieve/guia-implementacion.md`: DENAren *HttpMessageConverter* pertsonalizatuari buruzko oharra gehituta model object-ak Spring-en marshalatzeko (`ModelObjectConverterBase` `DN01CoreBootstrapRESTBootstrapConfigBase`-n), PDFak TODO gisa uzten zuena

Garbiketa eta akatsak:

- :material-minus: `arquitectura-dena-completa.md` aldi baterako orria kenduta (ES/EN/EU) eta bere erreferentziak nav-ean eta Person-Sync-eko aurkibidean: bere edukia jada `arquitectura/index.md`-n dago bateratuta
- :material-bug: «ficheo» → «fichero» akatsak zuzenduta (operativas/person-sync, arquitectura/index, arquitectura-servicios)

---

## v0.5.1 <small>— 2026-09-08</small> { #v051 }

**Person-Sync dokumentazio osoa DENA-Architecture.docx eta DENA-CORE-Services_for_admins.docx-etik ateratakoa.**

Arkitektura-eduki berria:

- :material-plus: "Person-Sync" atala hedatua Push, Pull On-line eta Pull Off-line-rekin
- :material-plus: Mermaid fluxu-diagramak Bespoke job flow-rako
- :material-plus: JSON payload adibideak (Push, Pull On-line, Bespoke requests)
- :material-plus: Job-aren egoerak dokumentatuta: REGISTERED, BEING_PROCESSED, FINISHED_OK, FINISHED_NOK
- :material-plus: Java API adibideak arquitectura-servicios.md-rako
- :material-plus: Word-etik ateratako irudiak: image18.png (Person-Sync Overview), image7.png (DENA Push)

Itzulpenak:

- :material-translate: arquitectura/index.md: eduki osoa EN eta EU-ra itzulita
- :material-translate: arquitectura/arquitectura-servicios.md: Java adibideak itzulita

Garbiketa:

- :material-minus: image8.png kenduta Admin Pull-etik (ez zegokion testuinguruari)
- :material-minus: arquitectura-dena-completa.md aldi baterako fitxategia arquitectura/index.md-n bateratua

---

## v0.5.0 <small>— 2026-08-24</small> { #v050 }

**Dokumentazioaren hobekuntza integrala: egitura, edukia, koherentzia eta itzulpenak.**

Zuzendutako inkoherentziak:

- :material-bug: "Informazio gehiago" atala hirukoiztuta arquitectura/index.md-n
- :material-bug: `REGISTRY` zuzenduta `REGISTER`-era (enum-aren balio kanonikoa) 6 fitxategitan
- :material-bug: Kolore-legenda okerra semantica/index-en (morea → horia)
- :material-bug: Data zaharkitua sistema-versionado.md-n
- :material-bug: TRANSLATION_TRACKER kontagailu kontraesankorrekin

Eduki berria:

- :material-plus: End-to-End adibide osoa (token + SRMD + Data-Retrieve + bash script)
- :material-plus: APIaren muga eta murrizketen orria (timeout dokumentatuak)
- :material-plus: Java Spring Boot kode-adibideak (controller, entity, metadata-sync service, token service)
- :material-plus: Glosarioa hedatua 6 terminorekin: Cold-Start, Konektore, Data Origin Instance, DENA-APP, DENA-CORE, SRMD

Segurtasun eta autentifikazioaren berregituraketa:

- :material-refresh: "Zure Sistemak DENA Deitzen Du" get-token + segurtasun-goiburuak integratzen ditu (eremuen sorrera)
- :material-refresh: "DENAk Zure Sistema Deitzen Du" JWT eredua + zerbitzuak + mekanismo alternatiboak integratzen ditu (OAuth, mTLS, CAS, API Key, Basic Auth, WS-Security)
- :material-minus: modelo.md, servicios.md eta endpoint-get-token.md kenduta (orri nagusietan integratuta)

Lehendik zegoen edukiaren hobekuntzak:

- :material-refresh: Data-Retrieve: adibide-JSONa interop egitura osoarekin (tolesgarria)
- :material-refresh: Data-Retrieve: "Erreferentzia-kodea" atala test-etarako eta DN00InteropHeaders-erako estekekin
- :material-refresh: Metadata-Sync: "zer aldatu zen eta noiz" zehaztapena (ez nork)
- :material-refresh: Metadata-Sync: fromDataOrigin, IDs vs OIDs, data origin errore klasikoaren dokumentazioa
- :material-refresh: ES/EN/EU index bateratua egitura narratibo berdinarekin

Hizkuntza inklusiboa:

- :material-refresh: Iragazketa osoa: "erabiltzaile" → "pertsona", "herritar" → "pertsona herritarra/herritartasuna"
- :material-refresh: ES, EN eta EU-n aplikatua (citizen → person, herritarra → pertsona)

Garbiketa:

- :material-minus: ADR hutsak kenduta (0001, 0002)
- :material-minus: Argitaratu gabeko legacy fitxategiak kenduta (vision-general-detallada, seguridad, servicios-core-admins)
- :material-minus: Itzulpen zaharkituak kenduta eta birsortuta

Itzulpenak:

- :material-translate: EN+EU itzulpen berriak edo eguneratuak aldatutako orri guztietarako
- :material-translate: operativas/data-retrieve, metadata-sync, person-sync (EN+EU)
- :material-translate: autenticacion/administracion-core-dena, core-dena-administracion (EN+EU)
- :material-translate: ejemplo-end-to-end, limites-api (EN+EU)

---

## v0.4.0 <small>— 2026-08-24</small> { #v040 }

**Semantika BASE v2.0 dokumentuaren integrazioa:**

- :material-plus: HTTP Goiburuak: request/response goiburuak, API bertsio-kontrola, segurtasun digest-ak
- :material-plus: Baimenak: printzipioak, arau-esparrua (DBEO), bizi-zikloa, formatua eta APIa
- :material-plus: DenaObjectRef: oinarrizko mota OID, timestamp eta URLarekin
- :material-plus: DENAProtocol: callback URLak, timeout-ak, HATEOAS
- :material-plus: DENAConsent: Data-Retrieve mezuetako oinarri gaitzailearen erreferentzia
- :material-plus: Status: erantzun-kodeak, DENAClientErrDetails, DENAServerErrDetails, DENAAsyncQueueData
- :material-plus: Mezu Motak: DenaFlowDirection, DenaMessageType, DenaInteropRouteDataItem, DenaPersonAndConsentGiven
- :material-plus: UserAgent: formatua jatorriaren arabera (app mugikorra, web, CORE, administrazioa)
- :material-plus: Sync Motak: DenaInteroperableDataTypeSync, DenaPersonDataSync, DenaPersonMetaDataSyncItem
- :material-refresh: OrgAdminRef hedatua orgId, officialId, objectOid, timestamp, url, egitura organizatiboarekin
- :material-refresh: PersonRef hedatua personId, objectOid, timestamp, url-rekin
- :material-refresh: tipos-dato-base: Hash (SHA-256) eta UserAgent gehituta
- :material-refresh: semantica-base/index: mezuaren egitura osoa (context, protocol, consent, status, data)
- :material-refresh: mkdocs.yml: nabigazioa orrialde berriekin eguneratuta
- :material-translate: EN eta EU itzulpenak orrialde berri eta eguneratu guztietarako (76/76)

---

## v0.3.38 <small>— 2026-07-04</small> { #v0338 }

**Dokumentazio-hobekuntzak:**

- :material-palette: CSS fitxategi zenbakituetan (`01`–`06`) berrantolatuta erantzukizunaren arabera
- :material-refresh: `extra.css` fitxategi zenbakituetara migratuta; legacy fitxategia hustu
- :material-image: Administrazioen logoak footer-ean gehituta (Ayto. Bilbao, Donosti, Vitoria, DFA, DFB, DFG, EUDEL)
- :material-format-size: Footer-eko logoen tamaina 60px-era handitu
- :material-bug: Dark mode aldagai faltsuak zuzendu `01-variables.css`, `02-material-overrides.css` eta `06-mermaid-diagrams.css`-en
- :material-bug: `registry` → `register` zuzenketaren masibo `registro-oficial.md`-n (es/en/eu)
- :material-web: Manrope tipografia tokiko fontetik Google Fonts-era migratuta

---

## v0.3.32 <small>— 2026-06-26</small> { #v0332 }

**Dokumentazio-hobekuntzak:**

- :material-palette: DENA kolore korporatiboen aplikazio osoa (#1D3328)
- :material-image: DENA logoa 64px-era tamainatu ikusgarritasun hobea lortzeko
- :material-view-grid: "DENA Operatiboak" sarrera-orria nabigazio bisualarekin
- :material-cogs: Atal operatiboen bateratzea menu nagusian
- :material-email: Laguntza-kontaktuaren integrazioa (admin-digital-data-dena@ejie.eus)
- :material-alert: Biltegi-bertsioaren oharrak dokumentazio osoan
- :material-star: Ikusizko koherentzia Material Design ikonoekin
- :material-navigation: Nabigazio sinplifikatua emojiak gabe
- :material-help: Kontaktu eta laguntza orri dedikatu bat

---

## v0.3.31 <small>— 2026-06-25</small> { #v0331 }

**Dokumentazio-hobekuntzak:**

- :material-refresh: `mkdocs-vars.yaml`-en eguneratutako aldagai zentralizatuak
- :material-refresh: Footer guztiak `{{ dena.version }}` eta `{{ dena.date }}` aldagaietara migratuta
- :material-refresh: Dokumentazio semantikoko bertsio-goiburuak aldagaiak erabiliz
- :material-plus: Mantentze-erraztasuna hobetua: bertsio-aldaketak fitxategi bakar batetik
- :material-bug: Dokumentazioko bertsioketa-inkoherentzien zuzenketa

---

## v0.3.26 <small>— 2026-06-11</small> { #v0326 }

**Dokumentazio-hobekuntzak:**

- :material-plus: Sarrera-orria berriro diseinatua Material for MkDocs-ekin
- :material-plus: "Hasteko gida" atala instalazio, komunikazio eta mock-arekin
- :material-plus: FAQ (Maiz egiten diren galderak)
- :material-plus: Terminoen glosarioa
- :material-plus: CSS pertsonalizatua DENA kolore korporatiboekin
- :material-plus: Laburdura teknikoetako aholkuak (OID, DIR3, SIA...)
- :material-plus: Aldagai berrerabilgarriak (`mkdocs-vars.yaml`)
- :material-refresh: Orri guztiak eguneratuta Material ezaugarriekin (admonitions, tabs, mermaid, grid cards)
- :material-refresh: Nabigazioa berrantolatuta fitxekin eta atal hedagarriekin

---

## v0.3.25 <small>— 2026-06-10</small> { #v0325 }

**Edukia:**

- :material-plus: DATA-RETRIEVE dokumentazio osoa (endpoint, objektuak, baliozkotzeak, erroreak, snippets)
- :material-plus: PERSON-SYNC dokumentazioa (Pull + Push, endpoints, ereduak)
- :material-plus: METADATA-SYNC dokumentazioa (endpoint)
- :material-plus: Data-Retrieve inplementazio-gida
- :material-plus: Mermaid diagrama interaktiboak semantikan
- :material-plus: Postman bildumak eguneratuta

---

## v0.2.0 <small>— 2026-03-15</small> { #v020 }

**Edukia:**

- :material-plus: Autentifikazio-dokumentazioa (Bezeroa ↔ DENA, Admin ↔ DENA)
- :material-plus: OAuth2 fluxu-diagramak
- :material-plus: get-token endpoint-a
- :material-plus: Oinarrizko semantika (REST Message egitura)

---

## v0.1.0 <small>— 2025-12-01</small> { #v010 }

**Edukia:**

- :material-plus: Biltegiko hasierako egitura
- :material-plus: Arkitektura orokorra (draw.io diagrama)
- :material-plus: Lehen datu-ereduak (DataTypeRef, PersonRef, OrgAdminRef)
- :material-plus: DevTools - DENA Admin Connection Test

---

## Bertsio-konbentzioa

| Formatua | Esanahia |
|---|---|
| `v0.X.Y` | Pre-release garapen-fasea |
| :material-plus: | Eduki berria |
| :material-refresh: | Eguneratutako edukia |
| :material-minus: | Ezabatutako edukia |
| :material-bug: | Errore-zuzenketa |

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
