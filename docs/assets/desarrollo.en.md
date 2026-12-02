# :material-package-variant: Development assets

DENA publishes several **Java libraries** you can use as Maven dependencies in your connector or service. They contain DENA's data and message model already coded, so you don't have to write by hand the classes or the JSON that DENA-CORE expects.

They are not mandatory: DENA communicates over REST and JSON, and you can integrate from any language by following the [Semantics](../semantica/index.md). If you work in Java, they save you work and formatting errors.

---

## Summary

| Library | What it is | What you use it for |
|---------|------------|---------------------|
| [dena-common-api](#dena-common-api) | DENA base model | Building the message `context` and the references to persons and administrations |
| [dena-common-interop-api](#dena-common-interop-api) | Interop message model | Working with the common structure of requests and responses |
| [dena-common-data-api](#dena-common-data-api) | Data type catalogue | Creating the data you return to DENA (records, payments, appointments, person...) |
| [dena-interop-common-data-test](#dena-interop-common-data-test) | Sample objects | Testing your connector with valid data |
| [r01f (Fabric)](#r01f-fabric) | Base framework | Common types and JSON serialization. Used by all the others |

Each library builds on the previous one:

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

When you declare one, Maven brings in the ones it needs. In most cases it is enough to declare the **dena-common-data-api** modules you use.

---

## How to get them

- **Source code:** on [GitHub DENA-Euskadi](https://github.com/DENA-Euskadi). Each library has its own repository, linked in its section.
- **Maven artifacts:** in the EJIE public repository: [https://bin.alm80.itbatera.euskadi.eus/repository/maven-public-releases/](https://bin.alm80.itbatera.euskadi.eus/repository/maven-public-releases/).
- **Requirements:** Java {{ dena.java_version }} and Maven {{ dena.maven_version }}.

Use the same version for all DENA libraries:

```xml
<properties>
    <dena.version>{{ dena.version }}</dena.version>
</properties>
```

---

## dena-common-api

**Repository:** [DENA-Euskadi/dena-common-api]({{ repos.common_api_tree }})

**What it is.** DENA's base library. It defines how things are identified in DENA (persons, administrations, data types) and the `context` that goes with every message.

**What it is used for.** To build and read the common part of any message: who sends it, which administration it goes to, which person it is about and what type it is. If you also call DENA-CORE from Java, the `denaCommonAPIClasses` module adds a base REST client and utilities for the DENA headers.

```xml
<dependency>
    <groupId>dena.api.common</groupId>
    <artifactId>denaCommonAPIModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

More detail: [Base semantics](../semantica/semantica-base/index.md).

---

## dena-common-interop-api

**Repository:** [DENA-Euskadi/dena-common-interop-api]({{ repos.common_interop_api_tree }})

**What it is.** The model of the **interop messages**: the `context` + `payload` structure shared by all requests and responses between DENA and the administrations, and the `status` block of the responses.

**What it is used for.** As the base of each operation's messages. You don't usually need to declare it: it comes with **dena-common-data-api**.

```xml
<dependency>
    <groupId>dena.api.common</groupId>
    <artifactId>denaCommonInteropAPIModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

---

## dena-common-data-api

**Repository:** [DENA-Euskadi/dena-common-data-api]({{ repos.common_data_api_tree }})

**What it is.** The **catalogue of data types** an administration can return to DENA: records, notifications, payments, appointments, person data, credentials, enrollments, etc.

**What it is used for.** To create in Java the data you return in a [Data-Retrieve](../operativas/data-retrieve.md), with the fields and values DENA expects. There is one module per data type. Each type has its own page under *Semantics › Data-Retrieve* (for example, [Person](../semantica/data-retrieve/data/persona.md)).

Available modules:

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

**Repository:** [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

**What it is.** A collection of **mock factories**: classes that build complete **dena-common-data-api** objects with sample data.

**What it is used for.** To test your connector without real data, and as a reference for how each data type is filled in Java. Each data type page links its factory in the *Tests and examples* section.

```xml
<dependency>
    <groupId>dena.test</groupId>
    <artifactId>denaTestCommonDataClasses</artifactId>
    <version>${dena.version}</version>
    <scope>test</scope>
</dependency>
```

```java
// Complete PersonData object, ready to use in a test
DN00PersonData personData = new DN99DENATestMockObjFactoryForPersonData().create();
```

---

## r01f (Fabric)

**What it is.** The Basque Government's base development framework. All DENA libraries are built on it. It is split into several families. To use the DENA libraries you don't need to declare any of them, except the marshaller (see below):

| Family | What it provides | How it comes in |
|--------|------------------|-----------------|
| `base` | Common types and JSON marshaller | The types, with all DENA libraries. The marshaller must be added |
| `security` | Security model | With **dena-common-api** |
| `businessservices` | REST client and Spring/Guice bootstrap | With `denaCommonAPIClasses` and the bootstrap modules |
| `coreservices` | Server-side infrastructure | Not used by the DENA libraries |

**Common types.** They come in automatically with the DENA libraries. They are types you will see in the model, such as `LanguageTexts` (multilingual texts), `ContactInfo` (contact data) or the identifiers (OIDs).

**JSON serialization.** DENA objects are converted to JSON and back with the r01f **marshaller**. The marshaller is in a separate artifact that the DENA model libraries do not include, so add it if you serialize in your code. You don't need it in tests, because it already comes with **dena-interop-common-data-test**.

```xml
<dependency>
    <groupId>r01.fabric.base.objectstreamer</groupId>
    <artifactId>r01fObjectStreamerClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

Usage:

```java
Marshaller marshaller = MarshallerBuilder
        .findTypesToMarshallAtJavaPackages(DN00AppCodes.API_JAVA_PACKAGE)
        .build();

String json = marshaller.forWriting().toJson(personData);
DN00PersonData read = marshaller.forReading().fromJson(json, DN00PersonData.class);
```

!!! tip "Spring MVC"
    To return DENA objects directly from a controller, see the [Implementation guide](../semantica/data-retrieve/guia-implementacion.md).

---

**See also:** [:octicons-arrow-right-24: Code examples](../ejemplos-codigo/index.md) · [:octicons-arrow-right-24: Base semantics](../semantica/semantica-base/index.md)

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
