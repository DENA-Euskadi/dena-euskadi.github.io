# :material-arrow-right-bold: Tu Sistema Llama a DENA

> **Version:** `v{{ dena.version }}` · **Fecha:** {{ dena.date }}

Cuando tu administracion realiza una llamada a DENA (enviar Metadata-Sync, consultar Person-Sync Pull, etc.), debe incluir autenticacion y cabeceras de seguridad.

---

## Flujo de autenticacion

``` mermaid
sequenceDiagram
    participant Admin as Tu Sistema
    participant IDP as DENA (login admins)
    participant DENA as CORE DENA

    Admin->>IDP: POST /admin-client/idb/api/interop/idb/auth/openid-connect/token (client_credentials)
    IDP-->>Admin: access_token (JWT, 5 min)
    Admin->>DENA: POST /api/... + Bearer token + Security Headers
    DENA-->>Admin: 200 OK
```

!!! note

    La URL completa es `BASE_URL` + la ruta. Sustituye `BASE_URL` por la URL de tu entorno y red (ver [Entornos y URLs](../../guia-inicio/entornos.md)). En PRO solo está disponible por Euskalsarea.

---

## 1. Obtener el token OAuth2

Tu sistema obtiene un token JWT de DENA usando el flujo OAuth2 `client_credentials`.

!!! info "Único punto de login (desde la versión 0.5.41)"
    Todas las administraciones obtienen el token en este endpoint, en cualquier entorno (solo cambia la URL base). Usa este endpoint en lugar de llamar directamente a Keycloak (`/auth/realms/DenaAuthAdmins/protocol/openid-connect/token`). El token que devuelve es válido para el resto de llamadas a DENA.

### Endpoint

```
POST /admin-client/idb/api/interop/idb/auth/openid-connect/token
Content-Type: application/x-www-form-urlencoded
```

### Parametros

| Campo | Tipo | Obligatorio | Descripcion |
|---|---|:---:|---|
| `grant_type` | `String` | :material-check: | `client_credentials` |
| `client_id` | `String` | :material-check: | Id de cliente provisionado por DENA |
| `client_secret` | `String` | :material-check: | Secreto de cliente provisionado por DENA |

### Ejemplo curl

```bash
curl -X POST \
  "${BASE_URL}/admin-client/idb/api/interop/idb/auth/openid-connect/token" \
  -H "Accept: application/json" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=<tu-client-id>" \
  --data-urlencode "client_secret=<tu-client-secret>"
```

### Respuesta exitosa (HTTP 200)

```json
{
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "expires_in": 300,
    "not-before-policy": 0,
    "refresh_expires_in": 0,
    "token_type": "Bearer"
}
```

| Campo | Descripcion |
|---|---|
| `access_token` | Token JWT a incluir en la cabecera `Authorization: Bearer <token>` |
| `expires_in` | Segundos hasta expiracion (tipicamente 300 = 5 min) |
| `refresh_expires_in` | `0`: no se devuelve refresh token |
| `token_type` | Siempre `Bearer` |

### Errores

Los errores siguen el formato común de DENA:

```json
{
    "message": "Missing [client_id] at the request payload",
    "code": 1002,
    "path": "/admin-client/idb/api/interop/idb/auth/openid-connect/token",
    "timestamp": "2026-10-05T10:00:00Z"
}
```

| Causa | HTTP | `code` |
|---|:---:|:---:|
| Falta `grant_type`, `client_id` o `client_secret` | `400` | `1002` |
| `grant_type` distinto de `client_credentials` | `400` | `1004` |

Si el `client_id` no existe o el `client_secret` es incorrecto, DENA rechaza el login con el error `INVALID_LOGIN_ID`.

### Renovacion del token

!!! warning "El token expira en 5 minutos"
    - Cachea el token mientras sea valido
    - Pide uno nuevo al mismo endpoint ~60 segundos (**leeway**) antes de la expiracion
    - No solicites un token nuevo en cada peticion

---

## 2. Cabeceras de seguridad

Ademas del token, cada llamada a DENA debe incluir cabeceras de seguridad que garantizan la integridad y trazabilidad del mensaje.

### Cabeceras obligatorias

| Header | Descripcion | Ejemplo |
|---|---|---|
| `Authorization` | Token JWT obtenido en el paso anterior | `Bearer eyJhbGciOiJSUzI1NiIs...` |
| `Content-Type` | Tipo de contenido | `application/json` |
| `Content-Digest` | Hash SHA-256 del body, codificado en Base64. Complementa `X-DENA-Data-Digest` | `SHA-256=:Rp/u+lTGp+VLFBrJGpC3BPw5Gf...=:` |
| `X-DENA-Message-Correlation-Id` | UUID unico generado por tu sistema para esta peticion. Se mantiene en todo el flujo para trazabilidad | `db761b72-1634-4fb0-b7f1-3c1ebbdbb1eb` |
| `X-DENA-This-TimeStamp` | Instante EPOCH (milisegundos) en el que tu sistema inicia la peticion | `1724500500000` |
| `X-DENA-Data-Digest` | Hash SHA-256 de la concatenación `timestamp + correlationId + body`, codificado en Base64 (ver generación más abajo) | `SHA-256=:Rp/u+lTGp+VLFBrJGpC3BPw5Gf...=:` |
| `X-DENA-ORG-ADMIN-ID` | **NIF/CIF de tu administración**. DENA lo usa para identificar el origen de cada petición y enrutar correctamente | `S4833001C` |

### Cabeceras opcionales

| Header | Descripcion | Ejemplo |
|---|---|---|
| `X-DENA-Origin-TimeStamp` | Instante EPOCH del inicio del flujo en el componente original. Se conserva inalterado entre componentes | `1724500500000` |
| `User-Agent` | Identificacion de tu sistema. Formato recomendado: `AdminX/<ver> <modulo>/<ver> (soporte@admin.eus)` | `MiAdmin/1.0 srmd-sender/1.0 (soporte@miadmin.eus)` |

### Generacion de los campos de seguridad

#### X-DENA-Message-Correlation-Id

Genera un UUID v4 aleatorio por cada peticion. Este ID se mantiene durante todo el procesamiento en DENA y aparece en los logs para facilitar la depuracion.

```java
String correlationId = UUID.randomUUID().toString();
// Resultado: "db761b72-1634-4fb0-b7f1-3c1ebbdbb1eb"
```

#### X-DENA-ORG-ADMIN-ID

El **NIF/CIF de tu administración**. DENA lo usa para identificar el origen de cada petición HTTP y para validar que las cabeceras de integridad son consistentes con el origen declarado.

```java
// El mismo valor que usas en context.originAdmin.id
String orgAdminId = "S4833001C"; // NIF/CIF de tu administración
```

!!! important "Obligatorio en todas las peticiones al endpoint DENA"
    Este header debe incluirse en **todas** las peticiones que tu administración envía a DENA (Metadata-Sync, Person-Sync Pull, etc.). El valor debe ser el NIF/CIF de tu administración, el mismo que configuras en DENA como identificador de tu organización.

    Si no lo incluyes, DENA no podrá identificar la administración de origen y la petición será rechazada.

#### X-DENA-This-TimeStamp

Instante actual en milisegundos desde EPOCH (1970-01-01T00:00:00Z):

```java
long timestamp = System.currentTimeMillis();
// Resultado: 1724500500000
```

#### X-DENA-Data-Digest

Hash SHA-256 de la concatenación **`timestamp + correlationId + body`**, codificado en **Base64**. El formato del valor es `SHA-256=:{base64}:`.

```java
import java.security.MessageDigest;
import java.nio.charset.StandardCharsets;
import java.util.Base64;

// X-DENA-Data-Digest = SHA-256=:base64(SHA256(timestamp + correlationId + body)):
public static String computeDenaDataDigest(String timestamp, String correlationId, String body)
        throws Exception {
    MessageDigest md = MessageDigest.getInstance("SHA-256");
    byte[] hash = md.digest((timestamp + correlationId + body).getBytes(StandardCharsets.UTF_8));
    return "SHA-256=:" + Base64.getEncoder().encodeToString(hash) + ":";
}
```

```python
import hashlib
import base64

# X-DENA-Data-Digest = SHA-256=:base64(SHA256(timestamp + correlationId + body)):
def compute_dena_data_digest(timestamp: str, correlation_id: str, body: str) -> str:
    data = (timestamp + correlation_id + body).encode('utf-8')
    hash_bytes = hashlib.sha256(data).digest()
    return "SHA-256=:" + base64.b64encode(hash_bytes).decode('utf-8') + ":"
```

!!! warning "El digest incluye timestamp y correlationId, no solo el body"
    La entrada del hash es la concatenación `timestamp + correlationId + body` (sin separadores). Calcular el hash solo sobre el body producirá un digest inválido y DENA rechazará la petición con 401.

---

## 3. Ejemplo completo de llamada

Peticion completa a DENA con todas las cabeceras (sustituye `BASE_URL` por la URL de tu entorno):

```bash
# 0. Obtener el token (ver apartado 1)
TOKEN=$(curl -s -X POST \
  "${BASE_URL}/admin-client/idb/api/interop/idb/auth/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=<tu-client-id>" \
  --data-urlencode "client_secret=<tu-client-secret>" | jq -r '.access_token')

# 1. Generar valores de seguridad
CORRELATION_ID=$(uuidgen | tr '[:upper:]' '[:lower:]')
TIMESTAMP=$(date +%s%3N)
ORG_ADMIN_ID="MI-ADMIN-CIF"  # NIF/CIF de tu administración
BODY='[{"admin":{"id":"MI-ADMIN"},"aboutPerson":{"id":"12345678A"},"someDataWasUpdatedAt":"2026-08-24T10:30:00.0000000Z","ofType":{"id":"ADMINISTRATIVE_RECORD"},"fromDataOriginInstance":"DEFAULT"}]'
DATA_DIGEST="SHA-256=:$(printf '%s' "${TIMESTAMP}${CORRELATION_ID}${BODY}" | openssl dgst -sha256 -binary | openssl base64 -A):"

# 2. Enviar con todas las cabeceras
curl -X POST "${BASE_URL}/sync/api/admin/interop/sync/metadata" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-DENA-Message-Correlation-Id: ${CORRELATION_ID}" \
  -H "X-DENA-This-TimeStamp: ${TIMESTAMP}" \
  -H "X-DENA-Data-Digest: ${DATA_DIGEST}" \
  -H "X-DENA-ORG-ADMIN-ID: ${ORG_ADMIN_ID}" \
  -H "User-Agent: MiAdmin/1.0 srmd-sender/1.0 (soporte@miadmin.eus)" \
  -d "${BODY}"
```

---

## 4. Credenciales

!!! info "Como obtener tus credenciales"

    Las credenciales (`client_id` y `client_secret`) las proporciona el equipo DENA durante la fase de alta de la administracion.
    
    Son especificas para cada administracion y entorno (PRE/PRO).
    
    **:material-email: Contacto:** [admin-digital-data-dena@ejie.eus](mailto:admin-digital-data-dena@ejie.eus)

---

!!! tip "Postman"

    Coleccion y environment Postman disponibles en [`docs/adjuntos/postman/`]({{ repos.docs_tree }}/docs/adjuntos/postman).

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
