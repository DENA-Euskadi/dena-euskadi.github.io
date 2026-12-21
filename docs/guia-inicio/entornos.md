# :material-lan: Entornos y URLs

> **Versión:** `v{{ dena.version }}` · **Fecha:** {{ dena.date }}

DENA tiene dos entornos, **PRE** (preproducción) y **PRO** (producción), y se accede a ellos por dos redes: **Internet** y **Euskalsarea** (la red corporativa del Gobierno Vasco). No todos los entornos están disponibles en las dos redes.

---

## URLs base

| Entorno | Red | URL base |
|---------|-----|----------|
| **PRE** | Internet | `{{ entornos.pre_internet }}` |
| **PRE** | Euskalsarea | `{{ entornos.pre_euskalsarea }}` |
| **PRO** | Euskalsarea | `{{ entornos.pro_euskalsarea }}` |

!!! warning "PRO solo está disponible por Euskalsarea"

    En producción no hay acceso por Internet. Todas las comunicaciones con DENA deben ir por Euskalsarea.

---

## ¿Qué URL uso?

- **Tu sistema está en Euskalsarea:** usa la URL de Euskalsarea del entorno que corresponda (PRE o PRO).
- **Tu sistema está en Internet:** solo puedes usar PRE. Para PRO necesitarás conectividad con Euskalsarea.

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
