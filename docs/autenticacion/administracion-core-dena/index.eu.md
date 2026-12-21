# :material-arrow-right-bold: Zure Sistemak DENA Deitzen Du

> **Bertsioa:** `v{{ dena.version }}` · **Data:** {{ dena.date }}

Zure administrazioak DENA-ri dei bat egiten dionean (Metadata-Sync bidali, Person-Sync Pull kontsultatu, etab.), autentifikazioa eta segurtasun-goiburuak sartu behar ditu.

---

## Autentifikazio-fluxua

``` mermaid
sequenceDiagram
    participant Admin as Zure Sistema
    participant IDP as DENA (login admins)
    participant DENA as CORE DENA

    Admin->>IDP: POST /admin-client/idb/api/interop/idb/auth/openid-connect/token (client_credentials)
    IDP-->>Admin: access_token (JWT, 5 min)
    Admin->>DENA: POST /api/... + Bearer token + Security Headers
    DENA-->>Admin: 200 OK
```

!!! note

    URL osoa `BASE_URL` + bidea da. Ordezkatu `BASE_URL` zure ingurunearen eta sarearen URLarekin (ikus [Inguruneak eta URLak](../../guia-inicio/entornos.md)). PRO-n Euskalsarea bidez bakarrik dago eskuragarri.

---

## 1. OAuth2 tokena lortu

Zure sistemak JWT token bat lortzen du DENA-tik, OAuth2 `client_credentials` fluxua erabiliz.

!!! info "Login-puntu bakarra (0.5.41 bertsiotik aurrera)"
    Administrazio guztiek tokena endpoint honetan lortzen dute, edozein ingurunetan (oinarri-URLa bakarrik aldatzen da). Erabili endpoint hau Keycloak zuzenean deitu beharrean (`/auth/realms/DenaAuthAdmins/protocol/openid-connect/token`). Itzultzen duen tokena baliozkoa da DENA-ri egindako gainerako deietarako.

### Endpoint-a

```
POST /admin-client/idb/api/interop/idb/auth/openid-connect/token
Content-Type: application/x-www-form-urlencoded
```

### Parametroak

| Eremua | Mota | Derrigorrezkoa | Deskribapena |
|---|---|:---:|---|
| `grant_type` | `String` | :material-check: | `client_credentials` |
| `client_id` | `String` | :material-check: | DENA-k hornitu duen bezero-identifikadorea |
| `client_secret` | `String` | :material-check: | DENA-k hornitu duen bezero-sekretua |

### curl adibidea

```bash
curl -X POST \
  "${BASE_URL}/admin-client/idb/api/interop/idb/auth/openid-connect/token" \
  -H "Accept: application/json" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=<zure-client-id>" \
  --data-urlencode "client_secret=<zure-client-secret>"
```

### Erantzun arrakastatsua (HTTP 200)

```json
{
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "expires_in": 300,
    "not-before-policy": 0,
    "refresh_expires_in": 0,
    "token_type": "Bearer"
}
```

| Eremua | Deskribapena |
|---|---|
| `access_token` | `Authorization: Bearer <token>` goiburuan sartu beharreko JWT tokena |
| `expires_in` | Iraungitzera arte geratzen diren segundoak (normalean 300 = 5 min) |
| `refresh_expires_in` | `0`: ez da refresh tokenik itzultzen |
| `token_type` | Beti `Bearer` |

### Erroreak

Erroreek DENA-ren formatu komuna jarraitzen dute:

```json
{
    "message": "Missing [client_id] at the request payload",
    "code": 1002,
    "path": "/admin-client/idb/api/interop/idb/auth/openid-connect/token",
    "timestamp": "2026-10-05T10:00:00Z"
}
```

| Kausa | HTTP | `code` |
|---|:---:|:---:|
| `grant_type`, `client_id` edo `client_secret` falta da | `400` | `1002` |
| `grant_type` ez da `client_credentials` | `400` | `1004` |

`client_id` ez bada existitzen edo `client_secret` okerra bada, DENA-k loginari uko egiten dio `INVALID_LOGIN_ID` errorearekin.

### Tokenaren berritzea

!!! warning "Tokena 5 minututan iraungitzen da"
    - Gorde tokena cachean baliozkoa den bitartean
    - Eskatu berri bat endpoint beretik, iraungitu baino ~60 segundo (**leeway**) lehenago
    - Ez eskatu token berri bat eskaera bakoitzeko

---

## 2. Segurtasun-goiburuak

Tokenaz gain, DENA-ri egindako dei bakoitzak segurtasun-goiburuak sartu behar ditu, mezuaren osotasuna eta trazabilitatea bermatzeko.

### Derrigorrezko goiburuak

| Header | Deskribapena | Adibidea |
|---|---|---|
| `Authorization` | Aurreko urratsean lortutako JWT tokena | `Bearer eyJhbGciOiJSUzI1NiIs...` |
| `Content-Type` | Eduki-mota | `application/json` |
| `Content-Digest` | Body-aren SHA-256 hash-a, Base64 formatuan kodifikatua. `X-DENA-Data-Digest` osatzen du | `SHA-256=:Rp/u+lTGp+VLFBrJGpC3BPw5Gf...=:` |
| `X-DENA-Message-Correlation-Id` | Zure sistemak eskaera honetarako sortutako UUID bakarra. Fluxu osoan mantentzen da trazabilitaterako | `db761b72-1634-4fb0-b7f1-3c1ebbdbb1eb` |
| `X-DENA-This-TimeStamp` | Zure sistemak eskaera abiarazten duen EPOCH unea (milisegundotan) | `1724500500000` |
| `X-DENA-Data-Digest` | `timestamp + correlationId + body` kateaketaren SHA-256 hash-a, Base64 formatuan kodifikatua (ikus beheko sorkuntza) | `SHA-256=:Rp/u+lTGp+VLFBrJGpC3BPw5Gf...=:` |
| `X-DENA-ORG-ADMIN-ID` | **Zure administrazioaren IFZ/IFK**. DENA-k eskaera bakoitzaren jatorria identifikatzeko eta behar bezala bideratzeko erabiltzen du | `S4833001C` |

### Aukerako goiburuak

| Header | Deskribapena | Adibidea |
|---|---|---|
| `X-DENA-Origin-TimeStamp` | Jatorrizko osagaian fluxua hasi zen EPOCH unea. Osagaien artean aldatu gabe mantentzen da | `1724500500000` |
| `User-Agent` | Zure sistemaren identifikazioa. Gomendatutako formatua: `AdminX/<bert> <modulua>/<bert> (laguntza@admin.eus)` | `NireAdmin/1.0 srmd-sender/1.0 (laguntza@nireadmin.eus)` |

### Segurtasun-eremuen sorrera

#### X-DENA-Message-Correlation-Id

Sortu UUID v4 ausazko bat eskaera bakoitzeko. ID hau DENA-n zehar prozesatze osoan mantentzen da eta logetan agertzen da arazketa errazteko.

```java
String correlationId = UUID.randomUUID().toString();
// Emaitza: "db761b72-1634-4fb0-b7f1-3c1ebbdbb1eb"
```

#### X-DENA-ORG-ADMIN-ID

Zure **administrazioaren IFZ/IFK zenbakia**. DENA-k HTTP eskaeraren jatorria identifikatzeko erabiltzen du.

```java
String orgAdminId = "S4833001C"; // Zure administrazioaren IFZ/IFK
```

!!! important "Nahitaezkoa DENA-ko endpoint guztietarako eskaerak"
    Header hau **eskaera guztietan** sartu behar da (Metadata-Sync, Person-Sync Pull, etab.). Balioa DENA-n konfiguratutako zure administrazioaren IFZ/IFK da.

    Ez baduzu sartzen, DENA-k ezin izango du jatorri-administrazioa identifikatu eta eskaera baztertuko da.

#### X-DENA-This-TimeStamp

Uneko unea milisegundotan EPOCH-etik (1970-01-01T00:00:00Z):

```java
long timestamp = System.currentTimeMillis();
// Emaitza: 1724500500000
```

#### X-DENA-Data-Digest

**`timestamp + correlationId + body`** kateaketaren SHA-256 hash-a, **Base64** formatuan kodifikatua. Goiburuaren balioaren formatua: `SHA-256=:{base64}:`.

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

!!! warning "Digest-ak timestamp eta correlationId barne hartzen ditu, ez gorputza soilik"
    Hash-aren sarrera `timestamp + correlationId + body` kateaketa da (bereizlerik gabe). Gorputzaren gainean bakarrik hash-a kalkulatzeak digest baliogabe bat eragingo du eta DENA-k eskaera 401 errorearekin baztertuko du.

---

## 3. Dei osoaren adibidea

Eskaera osoa DENA-ri goiburu guztiekin (ordezkatu `BASE_URL` zure ingurunearen URLarekin):

```bash
# 0. Tokena lortu (ikus 1. atala)
TOKEN=$(curl -s -X POST \
  "${BASE_URL}/admin-client/idb/api/interop/idb/auth/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=<zure-client-id>" \
  --data-urlencode "client_secret=<zure-client-secret>" | jq -r '.access_token')

# 1. Segurtasun-balioak sortu
CORRELATION_ID=$(uuidgen | tr '[:upper:]' '[:lower:]')
TIMESTAMP=$(date +%s%3N)
ORG_ADMIN_ID="NIRE-ADMIN-IFK"  # Zure administrazioaren IFZ/IFK
BODY='[{"admin":{"id":"MI-ADMIN"},"aboutPerson":{"id":"12345678A"},"someDataWasUpdatedAt":"2026-08-24T10:30:00.0000000Z","ofType":{"id":"RECORDS"},"fromDataOriginInstance":"DEFAULT"}]'
DATA_DIGEST="SHA-256=:$(printf '%s' "${TIMESTAMP}${CORRELATION_ID}${BODY}" | openssl dgst -sha256 -binary | openssl base64 -A):"

# 2. Goiburu guztiekin bidali
curl -X POST "${BASE_URL}/sync/api/admin/interop/sync/metadata" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-DENA-Message-Correlation-Id: ${CORRELATION_ID}" \
  -H "X-DENA-This-TimeStamp: ${TIMESTAMP}" \
  -H "X-DENA-Data-Digest: ${DATA_DIGEST}" \
  -H "X-DENA-ORG-ADMIN-ID: ${ORG_ADMIN_ID}" \
  -H "User-Agent: NireAdmin/1.0 srmd-sender/1.0 (laguntza@nireadmin.eus)" \
  -d "${BODY}"
```

---

## 4. Kredentzialak

!!! info "Nola lortu zure kredentzialak"

    Kredentzialak (`client_id` eta `client_secret`) DENA taldeak ematen ditu administrazioaren alta-fasean.
    
    Administrazio eta ingurune (PRE/PRO) bakoitzerako espezifikoak dira.
    
    **:material-email: Kontaktua:** [admin-digital-data-dena@ejie.eus](mailto:admin-digital-data-dena@ejie.eus)

---

!!! tip "Postman"

    Postman bilduma eta environment-a eskuragarri daude [`docs/adjuntos/postman/`]({{ repos.docs_tree }}/docs/adjuntos/postman) helbidean.

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
