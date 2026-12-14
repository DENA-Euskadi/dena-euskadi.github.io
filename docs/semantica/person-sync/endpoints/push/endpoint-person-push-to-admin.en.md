# Endpoint Person Push To Admin — Specification for Administrations

This document describes **what your administration must implement** to receive the person change notifications that DENA proactively sends (the *Push* mechanism).

---

## Who calls whom?

In Push, **DENA acts as the HTTP client** and your administration as the server:

``` mermaid
sequenceDiagram
    participant DENA as DENA (client)
    participant Admin as Your administration (server)

    Note over DENA: A person is registered / changed / deleted
    DENA->>Admin: POST <your-configured-url> (JSON body with the change)
    Admin->>Admin: Process the change (create / update / delete)
    Admin-->>DENA: 200 OK
```

!!! important "There is no predefined fixed route"

    DENA does **not** impose a specific path for your endpoint. Your administration exposes the endpoint at **the URL you have configured** in DENA. DENA will `POST` to **that** URL.

    The only thing DENA requires is that the URL accepts a `POST` with `Content-Type: application/json` and responds with the appropriate HTTP status code.

---

## When is it sent?

- DENA sends a notification when a person is **created** (`CREATED`), **modified** (`UPDATED`) or **deleted** (`DELETED`).
- Only administrations that have the **person synchronization** data origin (`person-sync`) configured in DENA receive it.
- Sending is **asynchronous**: DENA records the change and a periodic process sends it shortly afterwards. It is not immediate.

---

## Request

### Headers

| Header | Description |
|--------|-------------|
| `Content-Type` | Always `application/json` |
| `Authorization` | Only if your administration has security configured (see [Authentication](#authentication)) |
| `X-DENA-Message-Correlation-Id` | Notification identifier. Same value as `context.message.correlationId` |
| `X-DENA-This-TimeStamp` | Sending instant (*epoch* milliseconds) |
| `X-DENA-Origin-TimeStamp` | Message origin instant (*epoch* milliseconds) |
| `X-DENA-Data-Digest` | SHA-256 digest of `X-DENA-This-TimeStamp` + `X-DENA-Message-Correlation-Id` + body |
| `Content-Digest` | SHA-256 digest of the body |

The digest headers (`*-Digest`) let you check that the body has not been altered. Validating them is optional.

### Body

The body is a DENA interoperability message (`DN00PersonInteropPushToAdminNotificationMessage`) with two parts:

- **`context`**: message traceability information.
- **`payload`**: the notification with the person data. **This is what your administration must process.**

Real example of an `UPDATED`:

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

!!! note "Dates"

    All dates are ISO 8601 UTC and may carry up to 9 decimal places in the seconds (for example `2026-12-01T10:48:15.8892184Z`). Make sure your parser accepts them.

### `context`

You do not need to process it, but it is worth **storing the `correlationId`** in your logs: it lets you match the notification with DENA's traces.

| Field | Description |
|-------|-------------|
| `message.type` | Always `PERSON_PUSH_TO_ADMIN_REQ` |
| `message.correlationId` | Notification identifier (matches the `X-DENA-Message-Correlation-Id` header) |
| `message.interopRouteData` | DENA components the message has gone through, with their instant |
| `destinationAdmin` | Your administration (`id` and `oid` in DENA) |
| `subjectPerson` | Person the notification refers to (`id` and `oid`) |

### `payload.syncData`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `personRef` | [PersonRef](../../../semantica-base/modelo/person-ref.md) | ✅ | Reference to the person (`oid` and `id`). **This is the key to locate the person in your system** |
| `syncEvent` | `String` | ✅ | **What change occurred**: `CREATED`, `UPDATED` or `DELETED`. Determines the action to take (see [Per-event processing](#per-event-processing)) |
| `createDate` | `Instant` (ISO 8601) | ❌ | Date the person was registered in DENA |
| `lastUpdateDate` | `Instant` (ISO 8601) | ❌ | Date of the notified change. In a `DELETED`, it is the deletion date |
| `personHashes` | [PersonHashes](../../modelo/push/person-hashes.md) | ❌ | Hashes of the name and surnames. May be absent |

### `payload.person`

Full person data at the time of sending. **It is not sent in `DELETED`** (the field is absent or `null`): in that case use `syncData.personRef`.

| Field | Type | Description |
|-------|------|-------------|
| `oid` | `String` | Person identifier in DENA. It is stable: it never changes |
| `id` | `String` | Person's NIF/NIE. It may change |
| `fullName.name` | `String` | First name |
| `fullName.surname` | `String` | First surname |
| `fullName.surname2` | `String` | Second surname (may be absent) |
| `contactInfo` | `ContactInfo` | Contact data: `emailChannels`, `phoneChannels`, etc. (may be absent) |
| `lastChangeEvent` | `String` | Last change type recorded in DENA for the person |

The fields `entityVersion`, `numericId`, `personLastUpdateAt` and `trackingInfo` are **internal to DENA**. Your administration can ignore them.

!!! tip "OID vs ID: which to use as key"

    Store people by their **`oid`**, not by their `id` (NIF). The NIF can change (for example, an NIE that becomes a DNI). In that case you will receive an `UPDATED` with the **new** `id` and the same `oid`. DENA does not send the previous NIF: if you index by `id`, you will not be able to find the person.

---

## Per-event processing

| Event | Meaning | What your administration must do |
|-------|---------|----------------------------------|
| `CREATED` | A new person registered in DENA | Create the person with the `person` data. If it already exists, update it (*upsert*) |
| `UPDATED` | The person changed their data (name, contact, NIF...) | Update the person, locating them by `oid`. If it does not exist, create it (*upsert*) |
| `DELETED` | The person deleted their DENA account | Mark the person as deleted or deactivate their link with DENA, keeping their associated data. If it no longer exists, still respond `200` |

!!! warning "DELETED event: keep the data associated with the person"

    When an administration receives a `DELETED` event, it must update the person's status in its system to reflect that they **are no longer available in DENA**. To do so, it may mark them as deleted or deactivate their DENA link record.

    However, **this event does not imply deleting or modifying the data the administration has associated with that person**, such as notices, records, historical entries or other information belonging to its systems.

    This data must remain unchanged, since it is part of the information managed by the administration itself and its retention is independent of the person's presence in DENA.

---

## Response

Your administration signals the result **solely through the HTTP status code**:

- **`2xx`** (normally `200 OK`): the notification was processed successfully. **No body is required.**
- **`401` / `403`**: the token is invalid, has expired or lacks permissions. DENA treats it as an error and will retry the send, but it will keep failing until the security configuration is fixed (see [Authentication](#authentication)).
- **Any other code**: DENA treats it as an error and **will retry the send**.

!!! info "DENA only reads the HTTP code, not the response body"

    DENA interprets the result **only from the HTTP code**. The response body is not processed (at most it is logged).

    Return a code **faithful** to the actual result: do not return `200` if processing failed, or DENA will consider a person synchronized when they are not.

    Do not use a `4xx` for cases that are not really errors either (for example, a `DELETED` for a person you no longer have): DENA would retry it needlessly. Respond `200`.

If you want to return a body (optional), you can use the DENA interoperability response format, with the same `correlationId` and the `PERSON_PUSH_TO_ADMIN_RESP` type:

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

## Retries and timing

| Aspect | Behaviour |
|--------|-----------|
| Timeout per attempt | 10 seconds |
| Immediate retries | Up to 3 consecutive HTTP attempts, waiting 1 to 5 seconds between them |
| Later retries | If it keeps failing, DENA tries again in the next runs of the periodic process |
| Maximum | 5 processings. After that, the notification stays in error (`SYNCED_ERROR_TOO_MANY_ATTEMPTS`) and **is not sent again automatically** |

**Respond as quickly as possible, always under 10 seconds.** If your processing is expensive, store the notification, respond `200` and process it later.

---

## Authentication

DENA can authenticate against your administration with:

- **OAuth2** (*client credentials*): `Authorization: Bearer <access_token>`. DENA obtains the token automatically.
- **Bearer** with a fixed token: `Authorization: Bearer <token>`.
- **Basic**: `Authorization: Basic <credentials>`.

The mechanism and the credentials are configured in DENA for your administration. See the [Authentication](../../../../autenticacion/core-dena-administracion/index.md) section.

---

## HTTP codes

| Code | When to return it | Effect in DENA |
|------|-------------------|----------------|
| `200` | Notification processed (also if there was nothing to do) | Synchronized |
| `400` | Malformed or invalid body | Error, retried |
| `401` / `403` | Invalid token or no permissions | Error, retried |
| `500` / `503` | Internal error or service unavailable | Error, retried |

---

## Implementation checklist for the administration

1. **Expose a `POST` endpoint** at the URL configured in DENA, accepting `application/json`.
2. **Read `payload.syncData.syncEvent`** to decide the action (`CREATED`, `UPDATED` or `DELETED`).
3. **Locate the person by `payload.syncData.personRef.oid`**, never by the NIF.
4. **Apply the change** according to the event (*upsert* on `CREATED` and `UPDATED`).
5. **On `DELETED`**, mark the person as deleted or deactivate their DENA link and stop sending their SRMD, keeping their associated data. Remember that `person` is not sent.
6. **Respond `2xx`** only if processing succeeded, and in less than 10 seconds.
7. **Log the `correlationId`** to ease diagnostics.

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
