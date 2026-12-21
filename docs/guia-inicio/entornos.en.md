# :material-lan: Environments and URLs

> **Version:** `v{{ dena.version }}` · **Date:** {{ dena.date }}

DENA has two environments, **PRE** (pre-production) and **PRO** (production), and they are reached through two networks: **Internet** and **Euskalsarea** (the Basque Government corporate network). Not every environment is available on both networks.

---

## Base URLs

| Environment | Network | Base URL |
|-------------|---------|----------|
| **PRE** | Internet | `{{ entornos.pre_internet }}` |
| **PRE** | Euskalsarea | `{{ entornos.pre_euskalsarea }}` |
| **PRO** | Euskalsarea | `{{ entornos.pro_euskalsarea }}` |

!!! warning "PRO is only available through Euskalsarea"

    There is no Internet access in production. All communications with DENA must go through Euskalsarea.

---

## Which URL should I use?

- **Your system is in Euskalsarea:** use the Euskalsarea URL of the corresponding environment (PRE or PRO).
- **Your system is on the Internet:** you can only use PRE. For PRO you will need connectivity to Euskalsarea.

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
