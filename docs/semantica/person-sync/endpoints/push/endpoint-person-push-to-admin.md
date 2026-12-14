# Endpoint Person Push To Admin — Especificación para Administraciones

Este documento describe **qué debe implementar tu administración** para recibir las notificaciones de cambios de personas que DENA envía de forma proactiva (mecanismo *Push*).

---

## ¿Quién llama a quién?

En el Push, **DENA actúa como cliente HTTP** y tu administración como servidor:

``` mermaid
sequenceDiagram
    participant DENA as DENA (cliente)
    participant Admin as Tu administración (servidor)

    Note over DENA: Se registra / modifica / elimina una persona
    DENA->>Admin: POST <tu-url-configurada> (body JSON con el cambio)
    Admin->>Admin: Procesa el cambio (alta / actualización / borrado)
    Admin-->>DENA: 200 OK
```

!!! important "No hay una ruta fija predefinida"

    DENA **no impone** un path concreto para tu endpoint. Tu administración expone el endpoint en **la URL que hayas configurado** en DENA. DENA hará el `POST` contra **esa** URL.

    Lo único que DENA exige es que la URL acepte un `POST` con `Content-Type: application/json` y responda con el código de estado HTTP adecuado.

---

## ¿Cuándo se envía?

- DENA envía una notificación cuando una persona se **crea** (`CREATED`), se **modifica** (`UPDATED`) o se **elimina** (`DELETED`).
- Solo la reciben las administraciones que tienen configurado en DENA el origen de datos de **sincronización de personas** (`person-sync`).
- El envío es **asíncrono**: DENA registra el cambio y un proceso periódico lo envía poco después. No es inmediato.

---

## Petición (Request)

### Cabeceras

| Cabecera | Descripción |
|----------|-------------|
| `Content-Type` | Siempre `application/json` |
| `Authorization` | Solo si tu administración tiene seguridad configurada (ver [Autenticación](#autenticacion)) |
| `X-DENA-Message-Correlation-Id` | Identificador de la notificación. Es el mismo valor que `context.message.correlationId` |
| `X-DENA-This-TimeStamp` | Instante del envío (milisegundos *epoch*) |
| `X-DENA-Origin-TimeStamp` | Instante de origen del mensaje (milisegundos *epoch*) |
| `X-DENA-Data-Digest` | Huella SHA-256 de `X-DENA-This-TimeStamp` + `X-DENA-Message-Correlation-Id` + cuerpo |
| `Content-Digest` | Huella SHA-256 del cuerpo |

Las cabeceras de huella (`*-Digest`) permiten comprobar que el cuerpo no se ha alterado. Validarlas es opcional.

### Cuerpo

El cuerpo es un mensaje de interoperabilidad DENA (`DN00PersonInteropPushToAdminNotificationMessage`) con dos partes:

- **`context`**: información de trazabilidad del mensaje.
- **`payload`**: la notificación con los datos de la persona. **Es lo que tu administración debe procesar.**

Ejemplo real de un `UPDATED`:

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

!!! note "Fechas"

    Todas las fechas van en ISO 8601 UTC y pueden llevar hasta 9 decimales en los segundos (por ejemplo `2026-12-01T10:48:15.8892184Z`). Asegúrate de que tu parser las acepta.

### `context`

No necesitas procesarlo, pero conviene **guardar el `correlationId`** en tus logs: permite cruzar la notificación con las trazas de DENA.

| Campo | Descripción |
|-------|-------------|
| `message.type` | Siempre `PERSON_PUSH_TO_ADMIN_REQ` |
| `message.correlationId` | Identificador de la notificación (coincide con la cabecera `X-DENA-Message-Correlation-Id`) |
| `message.interopRouteData` | Componentes de DENA por los que ha pasado el mensaje, con su instante |
| `destinationAdmin` | Tu administración (`id` y `oid` en DENA) |
| `subjectPerson` | Persona a la que se refiere la notificación (`id` y `oid`) |

### `payload.syncData`

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|:-----------:|-------------|
| `personRef` | [PersonRef](../../../semantica-base/modelo/person-ref.md) | ✅ | Referencia a la persona (`oid` e `id`). **Es la clave para localizar a la persona en tu sistema** |
| `syncEvent` | `String` | ✅ | **Qué cambio ha ocurrido**: `CREATED`, `UPDATED` o `DELETED`. Determina la acción a realizar (ver [Procesamiento por evento](#procesamiento-por-evento)) |
| `createDate` | `Instant` (ISO 8601) | ❌ | Fecha de alta de la persona en DENA |
| `lastUpdateDate` | `Instant` (ISO 8601) | ❌ | Fecha del cambio notificado. En un `DELETED`, es la fecha del borrado |
| `personHashes` | [PersonHashes](../../modelo/push/person-hashes.md) | ❌ | Hashes del nombre y apellidos. Puede no venir |

### `payload.person`

Datos completos de la persona en el momento del envío. **No viene en los `DELETED`** (el campo no aparece o llega a `null`): en ese caso usa `syncData.personRef`.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `oid` | `String` | Identificador de la persona en DENA. Es estable: no cambia nunca |
| `id` | `String` | NIF/NIE de la persona. Puede cambiar |
| `fullName.name` | `String` | Nombre |
| `fullName.surname` | `String` | Primer apellido |
| `fullName.surname2` | `String` | Segundo apellido (puede no venir) |
| `contactInfo` | `ContactInfo` | Datos de contacto: `emailChannels`, `phoneChannels`, etc. (puede no venir) |
| `lastChangeEvent` | `String` | Último tipo de cambio registrado en DENA para la persona |

Los campos `entityVersion`, `numericId`, `personLastUpdateAt` y `trackingInfo` son **internos de DENA**. Tu administración puede ignorarlos.

!!! tip "OID vs ID: cuál usar como clave"

    Guarda a las personas por su **`oid`**, no por el `id` (NIF). El NIF puede cambiar (por ejemplo, un NIE que pasa a DNI). En ese caso recibirás un `UPDATED` con el **nuevo** `id` y el mismo `oid`. DENA no envía el NIF anterior: si indexas por `id`, no podrás encontrar a la persona.

---

## Procesamiento por evento

| Evento | Significado | Qué debe hacer tu administración |
|--------|-------------|----------------------------------|
| `CREATED` | Una persona nueva se ha registrado en DENA | Dar de alta a la persona con los datos de `person`. Si ya existe, actualizarla (*upsert*) |
| `UPDATED` | La persona ha cambiado sus datos (nombre, contacto, NIF...) | Actualizar la persona, localizándola por `oid`. Si no existe, darla de alta (*upsert*) |
| `DELETED` | La persona ha eliminado su cuenta en DENA | Marcar la persona como eliminada o dar de baja su vinculación con DENA, conservando sus datos asociados. Si ya no existe, responder igualmente `200` |

!!! warning "Evento DELETED: conservar los datos asociados a la persona"

    Cuando una administración recibe un evento `DELETED`, debe actualizar el estado de la persona en su sistema para reflejar que **ya no se encuentra disponible en DENA**. Para ello, podrá marcarla como eliminada o dar de baja su registro de vinculación con DENA.

    Sin embargo, **este evento no implica la eliminación ni modificación de los datos que la administración tenga asociados a esa persona**, como avisos, expedientes, registros históricos u otra información propia de sus sistemas.

    Estos datos deben permanecer inalterados, ya que forman parte de la información gestionada por la propia administración y su conservación es independiente de la presencia de la persona en DENA.

---

## Respuesta (Response)

Tu administración indica el resultado **exclusivamente mediante el código de estado HTTP**:

- **`2xx`** (normalmente `200 OK`): la notificación se ha procesado correctamente. **No es necesario devolver cuerpo.**
- **`401` / `403`**: el token no es válido, ha caducado o no tiene permisos. DENA lo considera un error y reintentará el envío, pero fallará igual hasta que se corrija la configuración de seguridad (ver [Autenticación](#autenticacion)).
- **Cualquier otro código**: DENA lo considera un error y **reintentará el envío**.

!!! info "DENA solo lee el código HTTP, no el cuerpo de la respuesta"

    DENA interpreta el resultado **únicamente a partir del código HTTP**. El cuerpo de la respuesta no se procesa (como mucho se registra en el log).

    Devuelve un código **fiel** al resultado real: no devuelvas `200` si el procesamiento ha fallado, o DENA dará por sincronizada una persona que no lo está.

    Tampoco uses un `4xx` para casos que en realidad no son errores (por ejemplo, un `DELETED` de una persona que ya no tienes): DENA lo reintentaría sin necesidad. Responde `200`.

Si quieres devolver un cuerpo (opcional), puedes usar el formato de respuesta de interoperabilidad DENA, con el mismo `correlationId` y el tipo `PERSON_PUSH_TO_ADMIN_RESP`:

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

## Reintentos y tiempos

| Aspecto | Comportamiento |
|---------|----------------|
| Tiempo de espera por intento | 10 segundos |
| Reintentos inmediatos | Hasta 3 intentos HTTP seguidos, con esperas de 1 a 5 segundos |
| Reintentos posteriores | Si sigue fallando, DENA vuelve a intentarlo en las siguientes ejecuciones del proceso periódico |
| Máximo | 5 procesamientos. Después, la notificación queda en error (`SYNCED_ERROR_TOO_MANY_ATTEMPTS`) y **no se vuelve a enviar automáticamente** |

**Responde lo antes posible, siempre por debajo de 10 segundos.** Si tu proceso es costoso, guarda la notificación, responde `200` y procésala después.

---

## Autenticación

DENA puede autenticarse ante tu administración con:

- **OAuth2** (*client credentials*): `Authorization: Bearer <access_token>`. DENA obtiene el token automáticamente.
- **Bearer** con un token fijo: `Authorization: Bearer <token>`.
- **Basic**: `Authorization: Basic <credenciales>`.

El mecanismo y las credenciales se configuran en DENA para tu administración. Consulta la sección de [Autenticación](../../../../autenticacion/core-dena-administracion/index.md).

---

## Códigos HTTP

| Código | Cuándo devolverlo | Efecto en DENA |
|--------|-------------------|----------------|
| `200` | Notificación procesada (también si no había nada que hacer) | Sincronizada |
| `400` | Cuerpo malformado o inválido | Error, se reintenta |
| `401` / `403` | Token inválido o sin permisos | Error, se reintenta |
| `500` / `503` | Error interno o servicio no disponible | Error, se reintenta |

---

## Checklist de implementación para la administración

1. **Exponer un endpoint `POST`** en la URL configurada en DENA, que acepte `application/json`.
2. **Leer `payload.syncData.syncEvent`** para decidir la acción (`CREATED`, `UPDATED` o `DELETED`).
3. **Localizar a la persona por `payload.syncData.personRef.oid`**, nunca por el NIF.
4. **Aplicar el cambio** según el evento (*upsert* en `CREATED` y `UPDATED`).
5. **En `DELETED`**, marcar la persona como eliminada o dar de baja su vinculación con DENA y dejar de enviar sus SRMD, conservando sus datos asociados. Recuerda que `person` no viene.
6. **Responder `2xx`** solo si se ha procesado bien, y en menos de 10 segundos.
7. **Registrar el `correlationId`** en tus logs para facilitar el diagnóstico.

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
