# :material-table-check: Compatibility matrix

Which endpoints are mandatory or optional depending on your integration type?

---

## By use case

| Capability | Data-Retrieve | Metadata-Sync | Person-Sync Pull | Person-Sync Push |
|---|:---:|:---:|:---:|:---:|
| **DENA queries data from my administration** | :material-check-bold:{ title="Mandatory" } | :material-minus:{ title="Optional" } | :material-minus:{ title="Optional" } | :material-minus:{ title="Optional" } |
| **I notify DENA when there are changes** | :material-close:{ title="Not applicable" } | :material-check-bold:{ title="Mandatory" } | :material-minus:{ title="Optional" } | :material-minus:{ title="Optional" } |
| **I maintain a list of persons (batch)** | :material-close:{ title="Not applicable" } | :material-close:{ title="Not applicable" } | :material-check-bold:{ title="Mandatory" } | :material-close:{ title="Not applicable" } |
| **I receive persons in real time** | :material-close:{ title="Not applicable" } | :material-close:{ title="Not applicable" } | :material-close:{ title="Not applicable" } | :material-check-bold:{ title="Mandatory" } |
| **Full integration** | :material-check-bold:{ title="Mandatory" } | :material-check-bold:{ title="Mandatory" } | :material-check-bold:{ title="Mandatory" } | :material-minus:{ title="Optional" } |

!!! note "Legend"

    - :material-check-bold: — Mandatory for this case
    - :material-minus: — Optional (recommended but not required)
    - :material-close: — Not applicable

---

## By role (who implements what)

| Endpoint | Who implements it | Who invokes it |
|---|---|---|
| `POST` Data-Retrieve (configurable URL; e.g. `/api/retrieveData`) | :material-domain: Administration | :material-swap-horizontal: DENA |
| `POST` Person Push (configurable URL) | :material-domain: Administration | :material-swap-horizontal: DENA |
| `POST ${BASE_URL}/sync/api/admin/interop/sync/metadata` (Metadata-Sync) | :material-swap-horizontal: DENA | :material-domain: Administration |
| `POST /api/admin/persons/sync/...` (Person-Sync Pull: bespokes/pregens) | :material-swap-horizontal: DENA | :material-domain: Administration |

!!! note

    `BASE_URL` is the DENA base URL. Replace `BASE_URL` with the URL of your environment and network (see [Environments and URLs](../guia-inicio/entornos.md)). In PRO it is only available through Euskalsarea.

> The endpoints **implemented by the administration** (Data-Retrieve and Person Push) are exposed at the URL the administration configures in DENA; the routes shown are examples/reference. The endpoints **implemented by DENA** (Metadata-Sync and Person-Sync Pull) have a fixed route.

---

## By data type

| `dataType.id` | Returned object | Documentation |
|---|---|---|
| `ADMINISTRATIVE_RECORD` | Administrative record | [expediente.md](../semantica/data-retrieve/data/expediente.md) |
| `ADMINISTRATIVE_NOTICE` | Notification | [notificacion.md](../semantica/data-retrieve/data/notificacion.md) |
| `PAYMENT_ONE_OFF_PAYMENT` | One-off payment | [pago.md](../semantica/data-retrieve/data/pago.md) |
| `PAYMENT_DIRECT_DEBIT_PAYMENT` | Direct debit | [pago.md](../semantica/data-retrieve/data/pago.md) |
| `SCHEDULE` | Appointment | [cita.md](../semantica/data-retrieve/data/cita.md) |
| `ADMINISTRATIVE_LEDGER` | Register ledger | [libro-registro.md](../semantica/data-retrieve/data/libro-registro.md) |
| `PERSON_DATA` | Person data | [persona.md](../semantica/data-retrieve/data/persona.md) |

!!! tip "You don't need to implement all types"

    Implement only the data types that your administration manages.
    If a type you don't have is requested, return `dataItems: []` with `code: "OK"`.

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
