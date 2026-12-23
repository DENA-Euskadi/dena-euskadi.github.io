# :material-history: Changelog

Historial de versiones de la documentación DENA.

---

## v0.5.41 <small>— 2026-12-18</small> { #v0541 }

!!! success "Actual"

**Nuevo endpoint único de login para administraciones, campo `coldStart` en Data-Retrieve y `participatingOrgUnits` como campo común.**

Data-Retrieve:

- :material-plus: `semantica/data-retrieve/data/campos-comunes.md` — **`participatingOrgUnits`**: pasa a ser campo común de todos los objetos. Documentados sus campos (`orgUnit`, `role`), los roles (`RESPONSIBLE`, `MANAGING`, `INFORMER`, `SOLVER`, `OTHER`) y que, si DENA necesita una sola unidad, toma la primera de la lista
- :material-refresh: `campos-comunes.md` — **`originAdmin`**: identifica la administración a la que pertenece el dato; basta con uno de `id`, `dir3Id` u `oid`. DENA completa `originAdmin` y `aboutPerson` cuando no vienen informados
- :material-plus: `endpoint-data-retrieve.md` — **`payload.coldStart`**: `true` cuando la recuperación de ese tipo de dato se hace por un registro SRMD de coldstart y no por un SRMD enviado por la administración ([arranque en frío](../arquitectura/configuracion.md))
- :material-refresh: `endpoint-data-retrieve.md` e `index.md` — **Request**: documentados todos los campos que envía el conector, separados en `context` y `payload` (`message.type`, `originAdmin` con valor `dena_connector`, `clientInstallment`, `dataOriginInstanceId`, `page`). Documentada la clase `DN00DataRetrieveRequest` del `payload`
- :material-refresh: `endpoint-data-retrieve.md` e `index.md` — **Response**: `itemsPagingContext` (`totalItemsCount`, `startPosition`); DENA trata como error cualquier código HTTP distinto de `200` y no lee su cuerpo; la persona no registrada también se responde con `200` y `dataItems: []` (nunca `404`); nota según `coldStart`; ejemplo de error con `SERVER_ERR`; `code` es informativo
- :material-refresh: `endpoint-data-retrieve.md` — **Autenticación**: mecanismos que usa el conector para llamar a la administración (OAuth2, Bearer, Basic, API key)
- :material-refresh: `endpoint-data-retrieve.md` — **Tiempos**: responder en menos de 10 s; DENA espera 10 s por intento, 30 s en total y reintenta hasta 3 veces con `500`, `502`, `503`, `504`, `408`, `425`, `429` y timeouts
- :material-bug: Eliminado `originRef` de `service` y `procedure` en los ejemplos (ya no existe en el modelo)
- :material-bug: `index.md`: `denaComponentId` `DENA_ADMIN` → `ADMIN`; tabla de códigos HTTP alineada con la del endpoint

Autenticación:

- :material-plus: `autenticacion/administracion-core-dena/index.md` — **Endpoint único de login**: `POST /admin-client/idb/api/interop/idb/auth/openid-connect/token` (OAuth2 `client_credentials`), el mismo para todas las administraciones y entornos. Se usa en lugar de la llamada directa a Keycloak
- :material-refresh: `administracion-core-dena/index.md` — formato de errores (`message`, `code`, `path`, `timestamp`; `1002` campo obligatorio ausente, `1004` `grant_type` no válido), no se devuelve refresh token y el ejemplo completo obtiene el token antes de llamar a Metadata-Sync
- :material-refresh: `seguridad/index.md` (flujo 3) y `guia-inicio/ejemplo-end-to-end.md` actualizados al nuevo endpoint de login

Ejemplo end-to-end (`guia-inicio/ejemplo-end-to-end.md`):

- :material-bug: URL de Metadata-Sync corregida a `/sync/api/admin/interop/sync/metadata`
- :material-bug: Request y response de Data-Retrieve alineadas con el endpoint (`destinationAdmin`, `ADMINISTRATIVE_RECORD`, `payload`, `data.type`, `recordData`); checklist con tiempo de respuesta de 10 s
- :material-plus: Nota sobre las cabeceras de seguridad obligatorias en las llamadas a DENA

Entornos y URLs:

- :material-plus: `guia-inicio/entornos.md` — nueva página con las URLs base de PRE (Internet y Euskalsarea) y de PRO (solo Euskalsarea), y entrada en el menú de Primeros Pasos
- :material-refresh: `administracion-core-dena/index.md`, `ejemplo-end-to-end.md`, `endpoint-sync-metadata.md` y `matriz-compatibilidad.md` — las URLs fijas pasan a `${BASE_URL}`, con una nota que remite a "Entornos y URLs"

JSON Schema:

- :material-plus: `adjuntos/json-schema.md` — nota sobre la versión del estándar (draft 2020-12)

Versiones:

- :material-refresh: Enlaces a código de `dena-common-api`, `dena-common-interop-api`, `dena-common-data-api` y `dena-interop-common-data-test` actualizados al tag `PUBLIC-v0.5.41`

---

## v0.5.30 <small>— 2026-12-02</small> { #v0530 }

**Semántica completa de Persona (`PERSON_DATA`), nueva página de Assets de desarrollo y contrato del Person Push corregido.**

Semántica de Persona (`semantica/data-retrieve/data/persona.md`, ES/EN/EU):

- :material-plus: **Ámbito del dato (`scope`)**: nueva sección con los cuatro valores válidos (`WHEN_INDIVIDUAL`, `WHEN_SELF_EMPLOYED`, `WHEN_THIRD_PARTY_EMPLOYED`, `WHEN_PUBLIC_SERVANT`), cuándo aplica cada uno y aviso de que el prefijo `WHEN_` es obligatorio
- :material-plus: **Estructura de `ContactInfo`**: documentado el contenido de `contactData.dataItems[].data`, que antes no tenía detalle:
    - canal de email (`addr`, `default`, `private`, `usage`, `usageDetails`)
    - canal de teléfono (`number`, `extension`, `type`, `default`, `private`, `usage`, `usageDetails`)
    - dirección postal (`geoPosition`): texto libre, desglose geográfico con `name` y `oid` de catálogo, escalera, piso y puerta, indicaciones multiidioma
    - coordenadas (`position2D`): equivalencia de `ETRS89`, `GOOGLE` y `ED50` con su código EPSG y cómo leer `x` e `y`
    - idioma preferido y marca `private`, a nivel de contacto y de canal
- :material-plus: **Datos bancarios (`bankAccountData`)**: aclarado que `data` es directamente el IBAN (tipo r01f `FinantialIDs.BankAccountID`)
- :material-refresh: **`lastChangedAt`**: explicado cómo lo usa DENA-CORE para mostrar el dato como NEW, UPDATED o UNCHANGED, y que debe ir en UTC
- :material-refresh: **Ejemplo JSON**: sustituido por el objeto real que construye el mock factory `DN99DENATestMockObjFactoryForPersonData`, con email, dos teléfonos, idioma preferido y dirección completa. Añadido el apartado *Cómo leer el ejemplo* y eliminado el ejemplo mínimo

Nueva página de Assets de desarrollo:

- :material-plus: `assets/desarrollo.md` — **Assets de desarrollo**: manual básico de las librerías Java públicas de DENA, qué es cada una y para qué se usa (ES/EN/EU):
    - `dena-common-api`: modelo base, `context` de los mensajes y referencias
    - `dena-common-interop-api`: estructura común de los mensajes interop
    - `dena-common-data-api`: catálogo de tipos de dato para Data-Retrieve
    - `dena-interop-common-data-test`: mock factories para tests
    - r01f (Fabric): framework base, tipos comunes y serialización JSON
- :material-plus: Incluye una tabla resumen, el diagrama de dependencias entre librerías, cómo obtenerlas (GitHub y repositorio Maven público de EJIE) y la dependencia Maven de cada una

Endpoint Person Push to Admin (`semantica/person-sync/endpoints/push/endpoint-person-push-to-admin.md`, ES/EN/EU):

- :material-bug: **Cuerpo de la petición**: corregido al mensaje que recibe realmente la administración (`DN00PersonInteropPushToAdminNotificationMessage`): `context` + `payload` con `syncData` y `person`. Eliminado el formato `dataOriginConfigForDataTypeInAdmin` + `notification`, que es un mensaje interno de DENA. Ejemplo sustituido por uno real del sandbox
- :material-bug: **`person`**: nombre y apellidos dentro de `fullName` (`name`, `surname`, `surname2`); aclarado que `person` no viene en los `DELETED` y qué campos son internos de DENA (`entityVersion`, `numericId`, `personLastUpdateAt`, `trackingInfo`)
- :material-bug: **Eventos**: solo `CREATED`, `UPDATED` y `DELETED`. Eliminado `ID_CHANGED`: un cambio de NIF llega como `UPDATED` con el nuevo `id` y el mismo `oid`
- :material-bug: **`personHashes`**: pasa a opcional (puede no venir)
- :material-bug: **Respuesta**: solo un `2xx` es éxito; cualquier otro código, incluidos los `4xx`, se reintenta. Eliminado el `404` de la tabla de códigos y el cuerpo de error `{ error, message }`, sustituido por la respuesta real `PERSON_PUSH_TO_ADMIN_RESP`. Añadida la explicación de los `401` / `403`
- :material-plus: **Nuevas secciones**: *¿Cuándo se envía?* (eventos, administraciones con `person-sync` configurado, envío asíncrono), *Cabeceras* (`Authorization`, `X-DENA-*`, `Content-Digest`) y *Reintentos y tiempos* (10 s por intento, hasta 3 intentos HTTP, máximo 5 procesamientos)
- :material-refresh: **Autenticación**: mecanismos admitidos (OAuth2, Bearer y Basic). Checklist actualizado: responder en menos de 10 s (antes 30 s) y registrar el `correlationId`

Versiones:

- :material-refresh: Enlaces a código de `dena-common-api`, `dena-common-interop-api`, `dena-common-data-api` y `dena-interop-common-data-test` actualizados al tag `PUBLIC-v0.5.30`
- :material-download: `assets/index.md` — enlace de descarga del Admin Proxy Person-Sync actualizado al release [`v0.5.30`](https://github.com/DENA-Euskadi/dena-admin-proxy-person-sync-rest/releases/tag/v0.5.30)

---

## v0.5.25 <small>— 2026-11-27</small> { #v0525 }

**Nueva guía de instalación y funcionamiento del Admin Proxy Person-Sync.**

- :material-plus: `assets/index.md` — **Admin Proxy Person-Sync**: conceptos clave, inicio rápido, instalación (`.jar` / `.war` en Tomcat 11), configuración, recarga con `/reload`, problemas frecuentes y funcionamiento de Push y Pull (ES/EN/EU)
- :material-download: Enlace de descarga al release [`v0.5.25`](https://github.com/DENA-Euskadi/dena-admin-proxy-person-sync-rest/releases/tag/v0.5.25) (`denaInteropAdminProxyPersonSyncREST-<version>.jar` / `.war`)

---

## v0.5.20 <small>— 2026-11-13</small> { #v0520 }

**Auditoría exhaustiva de documentación frente a código 0.5.20: correcciones de IDs, ejemplos reales del sandbox, nuevos modelos y revisión completa de semántica.**

Nuevos tipos de dato documentados:

- :material-plus: `semantica/data-retrieve/data/beneficio-economico.md` — **Beneficio económico** (`ECONOMIC_BENEFIT`): ayudas, subvenciones y prestaciones económicas (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/credencial-persona.md` — **Credencial de persona** (`PERSON_CREDENTIAL` · `PERSON_CREDENTIAL_FOR_BASQUE_LANGUAGE_DEGREE`): carnets, títulos y perfiles lingüísticos (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/datos-medicos.md` — **Datos médicos** (`PERSON_MEDICAL_DATA`): categoría especial RGPD (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/libro-registro.md` — **Libro registro** (`ADMINISTRATIVE_LEDGER`): asientos de entrada/salida. Sustituye al tipo obsoleto `registro-oficial` (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/matricula.md` — **Matrícula** (`PERSON_ENROLLMENT` · `PERSON_ACADEMIC_ENROLLMENT`): matrículas y matrículas académicas (ES/EN/EU)
- :material-plus: `semantica/data-retrieve/data/registro-persona.md` — **Registro de persona** (`ADMINISTRATIVE_PERSON_REGISTER` · `…FOR_HOUSING_PEV` · `…FOR_LAST_WILL` · `…FOR_REVISION_PEV`): registros PEV, últimas voluntades y revisiones (ES/EN/EU)

Actualizaciones del modelo y API (alineación con código 0.5.20):

- :material-bug: `semantica/data-retrieve/`: corregidos todos los DataType IDs de `context.dataType.id` en switch/match, tablas y ejemplos — de marshallTypeId camelCase (`scheduleItem`) al nombre del enum SCREAMING_SNAKE_CASE (`SCHEDULE`), que es el valor real que DENA envía. Impactaba `snippets-codigo` (Java/C#/Python/Node.js/PHP), `guia-implementacion`, `endpoint-data-retrieve`, `operativas/data-retrieve` y `referencia/matriz-compatibilidad`
- :material-bug: `semantica/data-retrieve/data/servicio-administrativo.md` + snippets: corregido `serviceNameByLanguage` → `nameByLanguage` (campo real `@MarshallField(as="nameByLanguage")` en `DN00AdmistrativeService`)
- :material-bug: `semantica/data-retrieve/guia-implementacion.md`: corregido campo de tipo de cita `"type": "IN_PERSON_APPOINTMENT"` → `"typeSchedule"` (campo real del enum `DN00ScheduleItemType`)
- :material-bug: `operativas/data-retrieve.md`: corregido snippet Java `UrlCollection.create().addItems(...)` (método inexistente) por patrón correcto `new UrlCollection(); urls.add(UrlCollectionItem.createFor(...))`
- :material-bug: `operativas/data-retrieve.md`: corregido tipo de mensaje `PERSON_FETCH_DATA` → `CLIENT_RETRIEVE_REQ/RESP`
- :material-bug: `operativas/metadata-sync.md` + `semantica/metadata-sync/`: corregido `ADMIN_NOTICE` → `ADMINISTRATIVE_NOTICE`; `RECORDS` → `ADMINISTRATIVE_RECORD` en múltiples ficheros
- :material-bug: `guia-inicio/ejemplo-end-to-end.md`: corregidos `"url"`/`"language"` → `"value"`/`"lang"` en URLs, `"fromDataOrigin"` → `"fromDataOriginInstance"`, y `RECORDS` → `ADMINISTRATIVE_RECORD`
- :material-plus: `semantica/semantica-base/http-headers.md` + `autenticacion/administracion-core-dena/`: documentado el header **`X-DENA-ORG-ADMIN-ID`** como **obligatorio** en todas las peticiones de administraciones a DENA — debe contener el NIF/CIF de la administración (mismo valor que `context.originAdmin.id`); añadido a la tabla de cabeceras obligatorias, sección explicativa con ejemplo y script bash actualizado
- :material-bug: `autenticacion/administracion-core-dena/index.md`: corregido algoritmo del digest — `X-DENA-Data-Digest` = SHA-256(**timestamp + correlationId + body**), no solo del body; encoding Base64 (no hex); formato `SHA-256=:{base64}:`
- :material-refresh: `semantica/semantica-base/modelo/data-type-ref.md`: reescrito orientado a administraciones externas — muestra IDs externos SCREAMING_SNAKE_CASE con enlace a la documentación de cada tipo; eliminadas referencias internas (marshallTypeId, clases Java)
- :material-refresh: `semantica/semantica-base/modelo/message-types.md`: completado con los 26 tipos del enum `DN00InteropMessageType` (pares `_REQ`/`_RESP`, origen→destino); añadidos `DENA_PERSON_ADMIN`, `DENA_PERSON_ADMIN_SYNC`, `DENA_SANDBOX_ADMIN` y `DENA_INTEROP_ADMIN_SYNC` en la tabla de componentes
- :material-refresh: `semantica/semantica-base/modelo/sync-types.md`: corregidos los IDs de `ofType` a SCREAMING_SNAKE_CASE; ejemplo actualizado con datos reales del sandbox
- :material-refresh: `semantica/metadata-sync/endpoint-sync-metadata.md`: URL corregida a `https://api-batera.pre.dena.eus/sync/api/admin/interop/sync/metadata`; ejemplos de request y response reemplazados por los reales del sandbox

Ejemplos reales del sandbox (logs de producción integrados):

- :material-plus: `semantica/data-retrieve/index.md`: ejemplos de request/response del sandbox real (SANDBOXCIF, SCHEDULE) con timestamps de 7 decimales; diagrama de request corregido (eliminados `protocol`, `originAdmin`, `userAgent` que no aparecen en el log real)
- :material-plus: `semantica/metadata-sync/index.md`: enriquecido con resumen del flujo, estructura del ítem SRMD, request/response real del sandbox, diagrama Mermaid y códigos HTTP
- :material-plus: `semantica/metadata-sync/modelo/sync-metadata-from-admin-to-core-item.md`: añadido campo `fromDataOriginInstance`, formato de 7 decimales para `someDataWasUpdatedAt`, ejemplo real del sandbox
- :material-plus: `semantica/person-sync/push.md`: añadida sección "Estructura del mensaje Push" con request/response reales del sandbox, diagrama Mermaid y tabla de campos
- :material-plus: Todos los ejemplos de `metadata-sync` y `person-sync` (ES/EN/EU) actualizados con logs reales del sandbox

Correcciones de URLs y diagramas Mermaid:

- :material-bug: Todos los `click` en diagramas Mermaid: corregidos paths relativos para URL-relative resolution (MkDocs usa trailing slash); afectados `data-retrieve/data/*.md`, `metadata-sync/modelo/*.md`
- :material-bug: `data-type-ref.md`: corregidas profundidades de links `../../../` → `../../` en tabla de tipos
- :material-bug: `expediente.md`: añadidas secciones `## applicationData` y `## recordData` para resolver anchors rotos

Sección Ayuda y Referencia:

- :material-bug: `referencia/faq.md`: `"data"` → `"payload"` en ejemplo vacío; `RECORDS` → `ADMINISTRATIVE_RECORD`
- :material-bug: `referencia/troubleshooting.md`: `"administrativeServiceProcedureRecord"` → `ADMINISTRATIVE_RECORD`; `"administration"` → `"destinationAdmin"`
- :material-bug: `referencia/matriz-compatibilidad.md`: tabla de tipos corregida (5 → 7 tipos con IDs correctos); URL Metadata-Sync con FQDN completo
- :material-refresh: `referencia/glosario.md`: entrada `messageType` corregida — apunta a `context.message.type` (no `data`)
- :material-refresh: `referencia/sistema-versionado.md`: versiones de ejemplo actualizadas a 0.5.20

Estructura de expediente alineada con 0.5.20:

- :material-bug: `endpoint-data-retrieve.md` + `snippets-codigo.md`: estructura del expediente actualizada a 0.5.20 — `recordData` anidado con `lastModifiedAt`, `applicationData` con `date`/`ledgerId`, `nameByLanguage` en servicio/procedimiento

- :material-translate: Todos los cambios reflejados en ES, EN y EU

---

## v0.5.4 <small>— 2026-10-20</small> { #v054 }

**Resalte de los campos comunes (heredados) en las fichas de tipo de dato de Data-Retrieve.**

Actualizaciones:

- :material-refresh: Todas las fichas de tipo de dato raíz de Data-Retrieve (cita, expediente, notificación, registro-oficial, pago, persona) marcan ahora los campos **comunes** heredados de `DN00DENADataExchangedObjectBase` (`oid`, `id`, `lastChangedAt`, `urls`) con una insignia <span class="field-badge--common">común</span> verde DENA en la tabla de atributos
- :material-plus: Los ejemplos JSON de cada ficha resaltan (en verde DENA) las líneas de los campos comunes y añaden una leyenda explicativa bajo el bloque de código, con referencia a [campos-comunes.md](../semantica/data-retrieve/data/campos-comunes.md)
- :material-bug: Añadido el campo obligatorio `lastChangedAt` (ausente) a la tabla de atributos y a todos los ejemplos JSON de cada tipo; es el campo que DENA-CORE usa para calcular el estado NEW/UPDATED/UNCHANGED en la UI
- :material-refresh: Completada la referencia "campos heredados" de cada ficha para incluir `lastChangedAt`
- :material-translate: Todos los cambios reflejados en ES, EN y EU

---

## v0.5.3 <small>— 2026-10-19</small> { #v053 }

**Publicación de los Swagger/OpenAPI de los servicios y actualización del JSON Schema de mensajes REST.**

Contenido nuevo:

- :material-plus: `operativas/metadata-sync.md`: nueva sección "API interactiva (Swagger)" con el enlace a la Swagger UI del servicio **admin-sync-rest** en PRE ([`/sync/swagger-ui`](https://api-batera.pre.dena.eus/sync/swagger-ui/index.html)) y a su especificación OpenAPI (`/sync/v3/api-docs`)
- :material-plus: `operativas/person-sync.md`: nueva sección "API interactiva (Swagger)" con los enlaces a las Swagger UI de **person-admin-sync-rest** ([`/person-sync/swagger-ui`](https://api-batera.pre.dena.eus/person-sync/swagger-ui/index.html)) y **person-admin-rest** ([`/person/swagger-ui`](https://api-batera.pre.dena.eus/person/swagger-ui/index.html)) en PRE

- :material-plus: Nueva página **Herramientas → Recursos Swagger** (`adjuntos/swagger.md`) que centraliza los enlaces a las Swagger UI (PRE) y a las especificaciones OpenAPI JSON de los tres servicios
- :material-plus: Nuevas páginas de endpoint **Consulta de Personas** (`semantica/person-sync/endpoints/query/`): Fetch (`/person/api/admin/persons/{oid}` y `/byId/{id}`), Head (`.../{oid}:head` y `.../byId/{id}:head`) y Search (`/person/api/admin/persons`), con request/response reales del servicio `person-admin-rest`; es la modalidad de Pull *on-line* (consulta REST en tiempo real). Enlazadas desde `person-sync/index.md` y el nav

Actualizaciones:

- :material-refresh: Operativas (Data-Retrieve, Metadata-Sync, Person-Sync): sección homogénea **Recursos disponibles** que enlaza Swagger UI (donde aplica), JSON Schema y Recursos Postman; en Data-Retrieve se aclara que el endpoint lo implementa la administración (sin Swagger de DENA)
- :material-refresh: `adjuntos/json-schema.md`: el JSON Schema se referencia ahora por la URL de PRE (`/jsonschema-utils/json-schema`, con `download=true`/`false`) en lugar de un fichero local; eliminado el fichero `docs/adjuntos/json-schema/dena-rest-messages.schema.json`
- :material-refresh: `referencia/faq.md`: la pregunta sobre Swagger/OpenAPI ahora enlaza directamente a las Swagger UI publicadas de cada servicio en lugar de indicar que estaban "en proceso de publicación"
- :material-translate: Todos los cambios reflejados en ES, EN y EU; entorno de referencia **PRE**

---

## v0.5.2 <small>— 2026-09-29</small> { #v052 }

**Sincronización de la documentación con la revisión de código 0.4.16 del API común DENA.**

Contenido nuevo:

- :material-plus: `arquitectura/arquitectura-servicios.md`: documentado el proxy REST base del cliente (`DN00ClientAPIRESTServiceProxyBase`) y la interfaz de marca de proxies CORE (`DN00IsDENACOREServiceProxy`), con su comportamiento (marshalling JSON, reintentos configurables)
- :material-plus: Nueva página del modelo de usuarios del security context (`seguridad/modelo-usuarios.md`): documentado el nuevo usuario de sistema de administración (`DN00DENAAdminSystemUser`) junto a los usuarios de persona y de gestión

Correcciones frente al código 0.4.16:

- :material-refresh: Modelo de refs (object-ref, person-ref, org-admin-ref, data-type-ref): campos reales `oid`/`id`/`dir3Id`; eliminados campos inexistentes (`objectOid`, `createTS`, `lastUpdateTS`, `deleteTS`, `url`, `personId`, `orgId`, `officialId`)
- :material-refresh: Modelo de interop message: estructura real `context` + `protocol` + `payload`; `context.message.{type,correlationId,interopRouteData}`; `flowDirection` derivado; simplificación (eliminada `__DN00IsInteropMessagePayload`)
- :material-refresh: Modelo de datos data-retrieve: `originAdmin`/`aboutPerson` (antes `*Ref`), añadido `lastChangedAt`
- :material-refresh: Semántica base: `status` (code/errorId/details), `consentOid`, `sync-types` (`DN00SyncMetaDataFromAdminToCOREItem`), http-headers y language-texts alineados con el código
- :material-refresh: Enlaces de código y ejemplos JSON (ES/EN/EU) actualizados al modelo real
- :material-refresh: `semantica/data-retrieve/data/pago.md`: añadida sección "Esquema del formato (`schema`)" con los 14 formatos soportados y aviso de validación DC no implementada
- :material-refresh: `semantica/data-retrieve/data/persona.md`: corregido el `entity` de ejemplo a `CAIXESBB` (BIC válido)
- :material-refresh: `semantica/data-retrieve/data/notificacion.md`: aclarado el campo `type` (enum `OFFICIAL_NOTICE`/`COMMUNICATION`, `DN00AdministrativeNoticeType`) frente al discriminador polimórfico `administrativeNotice`
- :material-refresh: `semantica/semantica-base/modelo/data-type-ref.md`: reescrita la explicación de `dataType` orientada a administraciones — separadas las tres piezas (`id`=`DN00DataTypeID`, `oid`=`DN00DataTypeOID`, contenedor `DN00DataTypeRef`) frente al catálogo `DN00DataTypeEnum`, dejando claro que basta con leer `dataType.id`
- :material-refresh: Corregidos ejemplos JSON donde el `oid` de `dataType` repetía el valor del `id` (ahora un GUID de ejemplo), evitando confusión

Correcciones de contenido (ejemplos verificados campo a campo contra el código 0.4.16):

- :material-bug: `pago.md`: valores del enum de frecuencia de domiciliación corregidos a los reales (`DAILY`/`WEEKLY`/`MONTHLY`/`QUARTERLY`/`YEARLY`, `r01f.types.datetime.TimeFrequency`); eliminados valores inexistentes (`BIWEEKLY`/`BIMONTHLY`/`BIANNUAL`/`ANNUAL`)
- :material-bug: `person-sync` (person-hashes, endpoint-person-push-to-admin): campo `allNamesHash` → `fullNameHash` (`DN00PersonHashes`)
- :material-bug: `metadata-sync` (endpoint-sync-metadata): tipo de mensaje `ADMIN_SYNC_METADATA` → `ADMIN_SRMD_SYNC_REQ`/`ADMIN_SRMD_SYNC_RESP` (`DN00InteropMessageType`)
- :material-bug: Campo `fromDataOrigin` → `fromDataOriginInstance` en ejemplos de SRMD (`DN00SyncMetaDataFromAdminToCOREItem`): metadata-sync, ejemplo-end-to-end, arquitectura, ejemplos-código, autenticación
- :material-bug: `denaComponentId` con valores inexistentes (`apiGateway`, `DENA_POSTMAN`, `DENA_INTEROP_ADMIN_SYNC`) corregidos a valores reales del enum `DN00InteropComponent` (`CLIENT_INSTALLMENT`/`DENA_CORE`/`DENA_ADMIN_CONNECTOR`/`ADMIN`) en endpoints de data-retrieve, metadata-sync y person-sync
- :material-bug: `endpoint-person-push-to-admin.md`: reescrito el modelo del push a la estructura real (`DN00PersonSyncPushToAdminFromCOREToConnectorInternalSide` → `notification` con `syncData` y `person`); eliminado el envelope interop y el tipo `PERSON_PUSH_TO_ADMIN` (inexistente en 0.4.16); respuesta descrita por código HTTP según `DN01PersonPushToAdminJobProcessor`
- :material-plus: Cada ficha de tipo de dato (expediente, notificación, registro-oficial, pago, cita, persona) indica ahora en su cabecera el ID de Tipo (DataTypeID) correspondiente, con el valor del enum `DN00DataTypeEnum`

Verificación:

- :material-check-all: Verificados los 92 enlaces a código fuente (`{% raw %}{{ repos.*_blob }}{% endraw %}`) contra el tag `PUBLIC-v0.4.16` de los mirrors públicos: todos resuelven correctamente
- :material-check-all: Contrastados campo a campo los ejemplos JSON/Java y tablas de todas las páginas de semántica, endpoints, metadata-sync y person-sync contra las clases reales 0.4.16
- :material-bug: `endpoint-sync-metadata.md` (SRMD): el `payload` de la petición es un **array** directo de items (`Collection<DN00SyncMetaDataFromAdminToCOREItem>`); eliminado el envoltorio `payload.items`. Respuesta: `code`/`errorId`/`details` a nivel raíz y `payload` = `DN00SyncMetaDataFromAdminCOREProcessingInfo` directo (transactionOid/receivedItemsCount/processedOK/processedNOK), sin el envoltorio `processingInfo`
- :material-bug: Ejemplos de código alineados al formato real de RETRIEVE (snippets-codigo en 5 lenguajes, guia-implementacion, ejemplos-codigo, ejemplo-end-to-end, operativas/data-retrieve, troubleshooting, errores-troubleshooting): petición con `context` (`subjectPerson`/`dataType`/`destinationAdmin`) y respuesta con `dataItems[].data`
- :material-bug: `endpoint-data-retrieve.md` (RETRIEVE): reescrita la petición al formato real que el conector envía a la administración — `context` con `subjectPerson`, `dataType` y `destinationAdmin` (verificado contra `DN01ConnectorRequestSerializer` y el conector demo1, `local/develop`) — en lugar del envoltorio interop completo. Aclarado que DENA **no impone la ruta**: postea a la URL que la administración configure (el conector base la expone en `/api/connector/retrieveData` como referencia). Corregida también la respuesta (`DN00DataRetrieveResponseFromAdmin`): cada elemento de `dataItems` envuelve el objeto en un campo `data`, con `proposedScheduleItems` e `itemsPagingContext`

Traducciones:

- :material-translate: Traducidas a EN y EU las páginas que solo existían en ES (arquitectura-servicios, configuracion, tipos-dato-base, data-retrieve/index)

Revisión de cabeceras HTTP y llamadas (verificado contra el traffic-flow y el conector demo1 en `local/develop`):

- :material-bug: `http-headers`: corregida la descripción de los digests contra `DN01HashService`/`DN00InteropHeaders` — `Content-Digest` = SHA-256 **solo del body**; `X-DENA-Data-Digest` = SHA-256 de `X-DENA-This-TimeStamp + X-DENA-Message-Correlation-Id + body`; formato real del valor `SHA-256=:<base64>:`; timestamps en milisegundos
- :material-minus: `http-headers`: eliminada la cabecera `If-Modified-Since` (documentada pero inexistente en el código)
- :material-plus: `http-headers`: añadido aviso de cabeceras obligatorias del traffic-flow (HTTP 400 si faltan; HTTP 401 si el digest no cuadra)
- :material-refresh: Person-Sync: añadidas las páginas de endpoint Pull pre-generado (por tipo y hora, y por OID); reescrito el endpoint Push (sin ruta fija: DENA postea a la URL configurada) con guía de procesamiento por evento (`CREATED`/`UPDATED`/`ID_CHANGED`/`DELETED`, incluida la recomendación de borrar los datos asociados en `DELETED`) y respuesta por código HTTP; corregida la ruta de descarga bespoke (`.../bespokes/{jobOid}/asset`)
- :material-bug: Rutas de endpoints alineadas: los endpoints que implementa la administración (Data-Retrieve, Person Push) usan la URL que la admin configura (rutas mostradas como ejemplo); metadata-sync = `/api/admin/interop/sync/metadata`; eliminadas rutas inexistentes (`/api/person-push`, `/syncMetadata`, `/persons/export`) en faq, matriz-compatibilidad y diagramas de metadata-sync
- :material-check-all: Verificados campo a campo contra el código los 8 tipos de dato de data-retrieve y sus enums de estado (record/notice/register/payment/directDebit, contactType, schedulePriority) y el modelo SRMD (`DN00SyncMetaDataFromAdminToCOREItem`, `DN00SyncMetaDataFromAdminCOREProcessingInfo`): alineados

Contenido nuevo (documentos y arquitecturas de referencia):

- :material-plus: Nuevo apartado **Herramientas → Documentos (PDF)** (`adjuntos/documentos.md`) con los PDF de referencia descargables (DENA-Architecture, DENA-CORE Services for Admins, DENA-CORE Services for Client App)
- :material-plus: Nueva página **Arquitectura → Arquitecturas de Referencia** (`arquitectura/arquitecturas-referencia.md`), fiel al apartado de integración del PDF de administraciones (Person Sync, envío SRMD con Apache NiFi + Kafka, y data-retrieve con DB views), con el diagrama oficial extraído del documento

Mejoras de contenido a partir del PDF (verificadas contra el código 0.4.16):

- :material-plus: `metadata-sync/index.md`: añadido el apartado "Cómo detectar los cambios en tu administración" (patrón qué+cuándo, tabla de BD de ejemplo y SQL con `COALESCE(LAST_UPDATED_AT, CREATED_AT)`)
- :material-plus: `data-retrieve/data/campos-comunes.md`: reforzada la importancia de `lastChangedAt` (por qué es crítico para el estado nuevo/actualizado en la UI de DENA-APP)
- :material-plus: `data-retrieve/guia-implementacion.md`: añadida nota sobre el *HttpMessageConverter* personalizado de DENA para marshalar model objects en Spring (`ModelObjectConverterBase` en `DN01CoreBootstrapRESTBootstrapConfigBase`), que el PDF dejaba como TODO

Limpieza y erratas:

- :material-minus: Eliminada la página temporal `arquitectura-dena-completa.md` (ES/EN/EU) y sus referencias en el nav y en el índice de Person-Sync: su contenido ya está consolidado en `arquitectura/index.md`
- :material-bug: Corregidas erratas «ficheo» → «fichero» (operativas/person-sync, arquitectura/index, arquitectura-servicios)

---

## v0.5.1 <small>— 2026-09-08</small> { #v051 }

**Documentación completa de Person-Sync extraída de DENA-Architecture.docx y DENA-CORE-Services_for_admins.docx.**

Contenido nuevo de arquitectura:

- :material-plus: Sección "Person-Sync" ampliada con Push, Pull On-line y Pull Off-line
- :material-plus: Diagramas de flujo Mermaid para Bespoke job flow
- :material-plus: Ejemplos de payloads JSON (Push, Pull On-line, Bespoke requests)
- :material-plus: Estados del job documentados: REGISTERED, BEING_PROCESSED, FINISHED_OK, FINISHED_NOK
- :material-plus: Ejemplos de API Java para arquitectura-servicios.md
- :material-plus: Imagen extraída de Word: image18.png (Person-Sync Overview), image7.png (DENA Push)

Traducciones:

- :material-translate: arquitectura/index.md: contenido completo traducido a EN y EU
- :material-translate: arquitectura/arquitectura-servicios.md: ejemplos Java traducidos

Limpieza:

- :material-minus: Eliminado image8.png de Admin Pull (no correspondía al contexto)
- :material-minus: Fichero temporal архитектура-dena-completa.md consolidado en arquitectura/index.md

---

## v0.5.0 <small>— 2026-08-24</small> { #v050 }

**Mejora integral de documentacion: estructura, contenido, consistencia y traducciones.**

Inconsistencias corregidas:

- :material-bug: Seccion "Mas informacion" triplicada en arquitectura/index.md
- :material-bug: `REGISTRY` corregido a `REGISTER` (valor canonico del enum) en 6 ficheros
- :material-bug: Leyenda de colores incorrecta en semantica/index (violeta → amarillo)
- :material-bug: Fecha obsoleta en sistema-versionado.md
- :material-bug: TRANSLATION_TRACKER con contadores contradictorios

Contenido nuevo:

- :material-plus: Ejemplo End-to-End completo (token + SRMD + Data-Retrieve + script bash)
- :material-plus: Pagina de limites y restricciones de la API (timeouts documentados)
- :material-plus: Ejemplos de codigo Java Spring Boot (controller, entity, metadata-sync service, token service)
- :material-plus: Glosario ampliado con 6 terminos: Cold-Start, Conector, Data Origin Instance, DENA-APP, DENA-CORE, SRMD

Reestructuracion de seguridad y autenticacion:

- :material-refresh: "Tu Sistema Llama a DENA" integra get-token + cabeceras de seguridad (generacion de campos)
- :material-refresh: "DENA Llama a Tu Sistema" integra modelo JWT + servicios + mecanismos alternativos (OAuth, mTLS, CAS, API Key, Basic Auth, WS-Security)
- :material-minus: Eliminados modelo.md, servicios.md y endpoint-get-token.md (integrados en paginas principales)

Mejoras de contenido existente:

- :material-refresh: Data-Retrieve: JSON de ejemplo con estructura interop completa (colapsable)
- :material-refresh: Data-Retrieve: seccion "Codigo de referencia" con enlaces a tests y DN00InteropHeaders
- :material-refresh: Metadata-Sync: matizacion "que cambio y cuando" (no el quien)
- :material-refresh: Metadata-Sync: documentacion de fromDataOrigin, IDs vs OIDs, error clasico data origin
- :material-refresh: index ES/EN/EU unificados con estructura narrativa identica

Lenguaje inclusivo:

- :material-refresh: Filtrado completo: "usuario" → "persona", "ciudadano/a" → "persona ciudadana/ciudadania"
- :material-refresh: Aplicado en ES, EN y EU (citizen → person, herritarra → pertsona)

Limpieza:

- :material-minus: ADRs vacios eliminados (0001, 0002)
- :material-minus: Ficheros legacy no publicados eliminados (vision-general-detallada, seguridad, servicios-core-admins)
- :material-minus: Traducciones obsoletas eliminadas y regeneradas

Traducciones:

- :material-translate: Traducciones EN+EU nuevas o actualizadas para todas las paginas modificadas
- :material-translate: operativas/data-retrieve, metadata-sync, person-sync (EN+EU)
- :material-translate: autenticacion/administracion-core-dena, core-dena-administracion (EN+EU)
- :material-translate: ejemplo-end-to-end, limites-api (EN+EU)

---

## v0.4.0 <small>— 2026-08-24</small> { #v040 }

**Incorporación del documento Semántica BASE v2.0:**

- :material-plus: HTTP Headers: cabeceras request/response, versionado API, digest de seguridad
- :material-plus: Consentimientos: principios, marco normativo (RGPD), ciclo de vida, formato y API
- :material-plus: DenaObjectRef: tipo base con OID, timestamps y URL
- :material-plus: DENAProtocol: URLs de callback, timeouts, HATEOAS
- :material-plus: DENAConsent: referencia a base habilitante en mensajes Data-Retrieve
- :material-plus: Status: códigos de respuesta, DENAClientErrDetails, DENAServerErrDetails, DENAAsyncQueueData
- :material-plus: Tipos de Mensaje: DenaFlowDirection, DenaMessageType, DenaInteropRouteDataItem, DenaPersonAndConsentGiven
- :material-plus: UserAgent: formato por origen (app móvil, web, CORE, administración)
- :material-plus: Tipos Sync: DenaInteroperableDataTypeSync, DenaPersonDataSync, DenaPersonMetaDataSyncItem
- :material-refresh: OrgAdminRef ampliado con orgId, officialId, objectOid, timestamps, url, estructura organizativa
- :material-refresh: PersonRef ampliado con personId, objectOid, timestamps, url
- :material-refresh: tipos-dato-base: añadidos Hash (SHA-256) y UserAgent
- :material-refresh: semantica-base/index: estructura completa del mensaje (context, protocol, consent, status, data)
- :material-refresh: mkdocs.yml: navegación actualizada con nuevas páginas
- :material-translate: Traducciones EN y EU para todas las páginas nuevas y actualizadas (76/76)

---

## v0.3.38 <small>— 2026-07-04</small> { #v0338 }

**Mejoras de documentación:**

- :material-palette: CSS reorganizado en ficheros numerados `01`–`06` por responsabilidad
- :material-refresh: `extra.css` migrado a ficheros numerados; fichero legacy vaciado
- :material-image: Logos de administraciones añadidos al footer (Ayto. Bilbao, Donosti, Vitoria, DFA, DFB, DFG, EUDEL)
- :material-format-size: Tamaño de logos del footer aumentado a 60px
- :material-bug: Corrección de variables dark mode faltantes en `01-variables.css`, `02-material-overrides.css` y `06-mermaid-diagrams.css`
- :material-bug: Corrección masiva `registry` → `register` en `registro-oficial.md` (es/en/eu)
- :material-web: Tipografía Manrope migrada de fuente local a Google Fonts

---

## v0.3.32 <small>— 2026-06-26</small> { #v0332 }

**Mejoras de documentación:**

- :material-palette: Aplicación completa de colores corporativos DENA (#1D3328)
- :material-image: Logo DENA redimensionado a 64px para mejor visibilidad
- :material-view-grid: Página de entrada "Operativas DENA" con navegación visual
- :material-cogs: Consolidación de secciones operativas en menú principal
- :material-email: Integración de contacto de soporte (admin-digital-data-dena@ejie.eus)
- :material-alert: Avisos de versión de repositorio en toda la documentación
- :material-star: Consistencia visual con iconos Material Design
- :material-navigation: Navegación simplificada sin emojis
- :material-help: Página de contacto y soporte dedicada

---

## v0.3.31 <small>— 2026-06-25</small> { #v0331 }

**Mejoras de documentación:**

- :material-refresh: Variables centralizadas actualizadas en `mkdocs-vars.yaml`
- :material-refresh: Todos los footers migrados a variables `{{ dena.version }}` y `{{ dena.date }}`
- :material-refresh: Headers de versión en documentación semántica usando variables
- :material-plus: Mantenibilidad mejorada: cambios de versión desde un solo archivo
- :material-bug: Corrección de inconsistencias de versionado en documentación

---

## v0.3.26 <small>— 2026-06-11</small> { #v0326 }

**Mejoras de documentación:**

- :material-plus: Página de entrada rediseñada con Material for MkDocs
- :material-plus: Sección "Guía de inicio" con instalación, comunicaciones y mock
- :material-plus: FAQ (Preguntas frecuentes)
- :material-plus: Glosario de términos
- :material-plus: Custom CSS con colores corporativos DENA
- :material-plus: Tooltips en siglas técnicas (OID, DIR3, SIA...)
- :material-plus: Variables reutilizables (`mkdocs-vars.yaml`)
- :material-refresh: Todas las páginas actualizadas con features de Material (admonitions, tabs, mermaid, grid cards)
- :material-refresh: Navegación reorganizada con tabs y secciones expandibles

---

## v0.3.25 <small>— 2026-06-10</small> { #v0325 }

**Contenido:**

- :material-plus: Documentación DATA-RETRIEVE completa (endpoint, objetos, validaciones, errores, snippets)
- :material-plus: Documentación PERSON-SYNC (Pull + Push, endpoints, modelos)
- :material-plus: Documentación METADATA-SYNC (endpoint)
- :material-plus: Guía de implementación Data-Retrieve
- :material-plus: Diagramas mermaid interactivos en semántica
- :material-plus: Colecciones Postman actualizadas

---

## v0.2.0 <small>— 2026-03-15</small> { #v020 }

**Contenido:**

- :material-plus: Documentación de autenticación (Cliente ↔ DENA, Admin ↔ DENA)
- :material-plus: Diagramas de flujo OAuth2
- :material-plus: Endpoint get-token
- :material-plus: Semántica base (estructura REST Message)

---

## v0.1.0 <small>— 2025-12-01</small> { #v010 }

**Contenido:**

- :material-plus: Estructura inicial del repositorio
- :material-plus: Arquitectura general (diagrama draw.io)
- :material-plus: Primeros modelos de datos (DataTypeRef, PersonRef, OrgAdminRef)
- :material-plus: DevTools - DENA Admin Connection Test

---

## Convención de versiones

| Formato | Significado |
|---|---|
| `v0.X.Y` | Fase de desarrollo pre-release |
| :material-plus: | Contenido nuevo |
| :material-refresh: | Contenido actualizado |
| :material-minus: | Contenido eliminado |
| :material-bug: | Corrección de errores |

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
