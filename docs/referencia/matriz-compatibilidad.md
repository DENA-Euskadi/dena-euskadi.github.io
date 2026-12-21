# :material-table-check: Matriz de compatibilidad

¿Qué endpoints son obligatorios u opcionales según tu tipo de integración?

---

## Por caso de uso

| Capacidad | Data-Retrieve | Metadata-Sync | Person-Sync Pull | Person-Sync Push |
|---|:---:|:---:|:---:|:---:|
| **DENA consulta datos de mi administración** | :material-check-bold:{ title="Obligatorio" } | :material-minus:{ title="Opcional" } | :material-minus:{ title="Opcional" } | :material-minus:{ title="Opcional" } |
| **Notifico a DENA cuando hay cambios** | :material-close:{ title="No aplica" } | :material-check-bold:{ title="Obligatorio" } | :material-minus:{ title="Opcional" } | :material-minus:{ title="Opcional" } |
| **Mantengo listado de personas (batch)** | :material-close:{ title="No aplica" } | :material-close:{ title="No aplica" } | :material-check-bold:{ title="Obligatorio" } | :material-close:{ title="No aplica" } |
| **Recibo personas en tiempo real** | :material-close:{ title="No aplica" } | :material-close:{ title="No aplica" } | :material-close:{ title="No aplica" } | :material-check-bold:{ title="Obligatorio" } |
| **Integración completa** | :material-check-bold:{ title="Obligatorio" } | :material-check-bold:{ title="Obligatorio" } | :material-check-bold:{ title="Obligatorio" } | :material-minus:{ title="Opcional" } |

!!! note "Leyenda"

    - :material-check-bold: — Obligatorio para este caso
    - :material-minus: — Opcional (recomendado pero no necesario)
    - :material-close: — No aplica

---

## Por rol (quién implementa qué)

| Endpoint | Quién lo implementa | Quién lo invoca |
|---|---|---|
| `POST` Data-Retrieve (URL configurable; ej. `/api/retrieveData`) | :material-domain: Administración | :material-swap-horizontal: DENA |
| `POST` Person Push (URL configurable) | :material-domain: Administración | :material-swap-horizontal: DENA |
| `POST ${BASE_URL}/sync/api/admin/interop/sync/metadata` (Metadata-Sync) | :material-swap-horizontal: DENA | :material-domain: Administración |
| `POST /api/admin/persons/sync/...` (Person-Sync Pull: bespokes/pregens) | :material-swap-horizontal: DENA | :material-domain: Administración |

!!! note

    `BASE_URL` es la URL base de DENA. Sustituye `BASE_URL` por la URL de tu entorno y red (ver [Entornos y URLs](../guia-inicio/entornos.md)). En PRO solo está disponible por Euskalsarea.

> Los endpoints que **implementa la administración** (Data-Retrieve y Person Push) se exponen en la URL que la administración configure en DENA; las rutas mostradas son ejemplos/referencia. Los endpoints que **implementa DENA** (Metadata-Sync y Person-Sync Pull) tienen ruta fija.

---

## Por tipo de dato

| `dataType.id` | Objeto devuelto | Documentación |
|---|---|---|
| `ADMINISTRATIVE_RECORD` | Expediente | [expediente.md](../semantica/data-retrieve/data/expediente.md) |
| `ADMINISTRATIVE_NOTICE` | Notificación | [notificacion.md](../semantica/data-retrieve/data/notificacion.md) |
| `PAYMENT_ONE_OFF_PAYMENT` | Pago único | [pago.md](../semantica/data-retrieve/data/pago.md) |
| `PAYMENT_DIRECT_DEBIT_PAYMENT` | Domiciliación bancaria | [pago.md](../semantica/data-retrieve/data/pago.md) |
| `SCHEDULE` | Cita | [cita.md](../semantica/data-retrieve/data/cita.md) |
| `ADMINISTRATIVE_LEDGER` | Libro registro | [libro-registro.md](../semantica/data-retrieve/data/libro-registro.md) |
| `PERSON_DATA` | Datos de persona | [persona.md](../semantica/data-retrieve/data/persona.md) |

!!! tip "No necesitas implementar todos los tipos"

    Implementa solo los tipos de dato que tu administración gestiona.
    Si te piden un tipo que no tienes, devuelve `dataItems: []` con `code: "OK"`.

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
