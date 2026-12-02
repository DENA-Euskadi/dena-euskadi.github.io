# :material-package-variant: Assets de desarrollo

DENA publica varias **librerías Java** que puedes usar como dependencia Maven en tu conector o servicio. Contienen el modelo de datos y de mensajes de DENA ya programado, así que no tienes que escribir a mano las clases ni el JSON que espera DENA-CORE.

No son obligatorias: DENA se comunica por REST y JSON, y puedes integrarte desde cualquier lenguaje siguiendo la [Semántica](../semantica/index.md). Si trabajas en Java, te ahorran trabajo y errores de formato.

---

## Resumen

| Librería | Qué es | Para qué la usas |
|----------|--------|------------------|
| [dena-common-api](#dena-common-api) | Modelo base de DENA | Construir el `context` de los mensajes y las referencias a personas y administraciones |
| [dena-common-interop-api](#dena-common-interop-api) | Modelo de los mensajes interop | Trabajar con la estructura común de peticiones y respuestas |
| [dena-common-data-api](#dena-common-data-api) | Catálogo de tipos de dato | Crear los datos que devuelves a DENA (expedientes, pagos, citas, persona...) |
| [dena-interop-common-data-test](#dena-interop-common-data-test) | Objetos de ejemplo | Probar tu conector con datos válidos |
| [r01f (Fabric)](#r01f-fabric) | Framework base | Tipos comunes y serialización JSON. Lo usan todas las anteriores |

Cada librería se apoya en la anterior:

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#FFFFFF"
    primaryTextColor: "#000000"
    primaryBorderColor: "#CCCCCC"
    lineColor: "#4A4A4A"
    fontSize: "12px"
---
flowchart BT
    R01F["<b>r01f (Fabric)</b>"]
    API["<b>dena-common-api</b>"]
    INTEROP["<b>dena-common-interop-api</b>"]
    DATA["<b>dena-common-data-api</b>"]
    TEST["<b>dena-interop-common-data-test</b>"]

    API --> R01F
    INTEROP --> API
    DATA --> INTEROP
    TEST --> DATA

    style R01F fill:#f5f5f5,stroke:#666666,color:#000000,rx:6,ry:6
    style API fill:#dae8fc,stroke:#6c8ebf,color:#000000,rx:6,ry:6
    style INTEROP fill:#dae8fc,stroke:#6c8ebf,color:#000000,rx:6,ry:6
    style DATA fill:#ffe6cc,stroke:#d79b00,color:#000000,rx:8,ry:8
    style TEST fill:#d5e8d4,stroke:#82b366,color:#000000,rx:6,ry:6
```

Al declarar una, Maven trae las que necesita. En la mayoría de los casos basta con declarar los módulos de **dena-common-data-api** que uses.

---

## Cómo obtenerlas

- **Código fuente:** en [GitHub DENA-Euskadi](https://github.com/DENA-Euskadi). Cada librería tiene su repositorio, enlazado en su sección.
- **Artefactos Maven:** en el repositorio público de EJIE: [https://bin.alm80.itbatera.euskadi.eus/repository/maven-public-releases/](https://bin.alm80.itbatera.euskadi.eus/repository/maven-public-releases/).
- **Requisitos:** Java {{ dena.java_version }} y Maven {{ dena.maven_version }}.

Usa la misma versión para todas las librerías DENA:

```xml
<properties>
    <dena.version>{{ dena.version }}</dena.version>
</properties>
```

---

## dena-common-api

**Repositorio:** [DENA-Euskadi/dena-common-api]({{ repos.common_api_tree }})

**Qué es.** La librería base de DENA. Define cómo se identifican las cosas en DENA (personas, administraciones, tipos de dato) y el `context` que acompaña a cada mensaje.

**Para qué se usa.** Para montar y leer la parte común de cualquier mensaje: quién lo envía, a qué administración va, sobre qué persona trata y de qué tipo es. Si además llamas a DENA-CORE desde Java, el módulo `denaCommonAPIClasses` añade un cliente REST base y utilidades para las cabeceras DENA.

```xml
<dependency>
    <groupId>dena.api.common</groupId>
    <artifactId>denaCommonAPIModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

Más detalle: [Semántica base](../semantica/semantica-base/index.md).

---

## dena-common-interop-api

**Repositorio:** [DENA-Euskadi/dena-common-interop-api]({{ repos.common_interop_api_tree }})

**Qué es.** El modelo de los **mensajes interop**: la estructura `context` + `payload` que comparten todas las peticiones y respuestas entre DENA y las administraciones, y el bloque `status` de las respuestas.

**Para qué se usa.** Como base de los mensajes de cada operativa. Normalmente no hace falta declararla: llega con **dena-common-data-api**.

```xml
<dependency>
    <groupId>dena.api.common</groupId>
    <artifactId>denaCommonInteropAPIModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

---

## dena-common-data-api

**Repositorio:** [DENA-Euskadi/dena-common-data-api]({{ repos.common_data_api_tree }})

**Qué es.** El **catálogo de tipos de dato** que una administración puede devolver a DENA: expedientes, notificaciones, pagos, citas, datos de persona, credenciales, matrículas, etc.

**Para qué se usa.** Para crear en Java los datos que devuelves en un [Data-Retrieve](../operativas/data-retrieve.md), con los campos y valores que espera DENA. Hay un módulo por tipo de dato. Cada tipo tiene su ficha en *Semántica › Data-Retrieve* (por ejemplo, [Persona](../semantica/data-retrieve/data/persona.md)).

Módulos disponibles:

```xml
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIPaymentModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIAdministrativeNoticeModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIAdministrativeServicesModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIScheduleModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIPersonDataModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIPersonCredentialModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIEconomicBenefitModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIAdministrativeLedgerModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIAdministrativePersonRegisterModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
<dependency>
    <groupId>dena.api.common.data</groupId>
    <artifactId>denaCommonDataAPIPersonEnrollmentModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

---

## dena-interop-common-data-test

**Repositorio:** [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

**Qué es.** Una colección de **mock factories**: clases que construyen objetos de **dena-common-data-api** completos, con datos de ejemplo.

**Para qué se usa.** Para probar tu conector sin datos reales y como referencia de cómo se rellena cada tipo de dato en Java. Cada ficha de tipo de dato enlaza su factory en el apartado *Tests y ejemplos*.

```xml
<dependency>
    <groupId>dena.test</groupId>
    <artifactId>denaTestCommonDataClasses</artifactId>
    <version>${dena.version}</version>
    <scope>test</scope>
</dependency>
```

```java
// Objeto PersonData completo, listo para usar en un test
DN00PersonData personData = new DN99DENATestMockObjFactoryForPersonData().create();
```

---

## r01f (Fabric)

**Qué es.** El framework base de desarrollo del Gobierno Vasco. Todas las librerías DENA están construidas sobre él. Se divide en varias familias. Para usar las librerías DENA no tienes que declarar ninguna, salvo el marshaller (ver abajo):

| Familia | Qué aporta | Cómo llega |
|---------|------------|------------|
| `base` | Tipos comunes y marshaller JSON | Los tipos, con todas las librerías DENA. El marshaller hay que añadirlo |
| `security` | Modelo de seguridad | Con **dena-common-api** |
| `businessservices` | Cliente REST y arranque con Spring/Guice | Con `denaCommonAPIClasses` y los módulos bootstrap |
| `coreservices` | Infraestructura del lado servidor | No la usan las librerías DENA |

**Tipos comunes.** Llegan solos con las librerías DENA. Son tipos que verás en el modelo, como `LanguageTexts` (textos multiidioma), `ContactInfo` (datos de contacto) o los identificadores (OIDs).

**Serialización JSON.** Los objetos DENA se convierten a JSON y al revés con el **marshaller** de r01f. El marshaller está en un artefacto aparte que las librerías de modelo DENA no incluyen, así que añádelo si serializas en tu código. En los tests no hace falta, porque ya viene con **dena-interop-common-data-test**.

```xml
<dependency>
    <groupId>r01.fabric.base.objectstreamer</groupId>
    <artifactId>r01fObjectStreamerClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

Uso:

```java
Marshaller marshaller = MarshallerBuilder
        .findTypesToMarshallAtJavaPackages(DN00AppCodes.API_JAVA_PACKAGE)
        .build();

String json = marshaller.forWriting().toJson(personData);
DN00PersonData leido = marshaller.forReading().fromJson(json, DN00PersonData.class);
```

!!! tip "Spring MVC"
    Para devolver objetos DENA directamente desde un controlador, consulta la [Guía de implementación](../semantica/data-retrieve/guia-implementacion.md).

---

**Ver también:** [:octicons-arrow-right-24: Ejemplos de código](../ejemplos-codigo/index.md) · [:octicons-arrow-right-24: Semántica base](../semantica/semantica-base/index.md)

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
