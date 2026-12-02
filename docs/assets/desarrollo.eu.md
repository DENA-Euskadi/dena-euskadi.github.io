# :material-package-variant: Garapen-assetak

DENAk hainbat **Java liburutegi** argitaratzen ditu, zure konektorean edo zerbitzuan Maven mendekotasun gisa erabil ditzakezunak. DENAren datu- eta mezu-eredua dagoeneko programatuta dakarte; beraz, ez dituzu eskuz idatzi behar DENA-COREk espero dituen klaseak eta JSONa.

Ez dira derrigorrezkoak: DENA REST eta JSON bidez komunikatzen da, eta edozein lengoaiatatik integra zaitezke [Semantika](../semantica/index.md) jarraituz. Javan lan egiten baduzu, lana eta formatu-akatsak aurrezten dizkizute.

---

## Laburpena

| Liburutegia | Zer da | Zertarako erabiltzen duzu |
|-------------|--------|---------------------------|
| [dena-common-api](#dena-common-api) | DENAren oinarrizko eredua | Mezuen `context`-a eta pertsonen eta administrazioen erreferentziak eraikitzeko |
| [dena-common-interop-api](#dena-common-interop-api) | Interop mezuen eredua | Eskaeren eta erantzunen egitura komunarekin lan egiteko |
| [dena-common-data-api](#dena-common-data-api) | Datu-moten katalogoa | DENAri itzultzen dizkiozun datuak sortzeko (espedienteak, ordainketak, hitzorduak, pertsona...) |
| [dena-interop-common-data-test](#dena-interop-common-data-test) | Adibide-objektuak | Zure konektorea datu baliodunekin probatzeko |
| [r01f (Fabric)](#r01f-fabric) | Oinarrizko frameworka | Mota komunak eta JSON serializazioa. Aurreko guztiek erabiltzen dute |

Liburutegi bakoitza aurrekoaren gainean eraikita dago:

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

Bat deklaratzean, Mavenek behar dituenak ekartzen ditu. Kasu gehienetan, nahikoa da erabiltzen dituzun **dena-common-data-api** moduluak deklaratzea.

---

## Nola lortu

- **Iturburu-kodea:** [GitHub DENA-Euskadi](https://github.com/DENA-Euskadi)-n. Liburutegi bakoitzak bere biltegia du, bere atalean estekatuta.
- **Maven artefaktuak:** EJIEren biltegi publikoan: [https://bin.alm80.itbatera.euskadi.eus/repository/maven-public-releases/](https://bin.alm80.itbatera.euskadi.eus/repository/maven-public-releases/).
- **Eskakizunak:** Java {{ dena.java_version }} eta Maven {{ dena.maven_version }}.

Erabili bertsio bera DENA liburutegi guztietarako:

```xml
<properties>
    <dena.version>{{ dena.version }}</dena.version>
</properties>
```

---

## dena-common-api

**Biltegia:** [DENA-Euskadi/dena-common-api]({{ repos.common_api_tree }})

**Zer da.** DENAren oinarrizko liburutegia. DENAn gauzak nola identifikatzen diren definitzen du (pertsonak, administrazioak, datu-motak), baita mezu bakoitzarekin doan `context`-a ere.

**Zertarako erabiltzen da.** Edozein mezuren zati komuna muntatzeko eta irakurtzeko: nork bidaltzen duen, zein administraziotara doan, zein pertsonari buruzkoa den eta zein motatakoa den. Javatik DENA-COREri deitzen badiozu, `denaCommonAPIClasses` moduluak oinarrizko REST bezero bat eta DENA goiburuetarako utilitateak gehitzen ditu.

```xml
<dependency>
    <groupId>dena.api.common</groupId>
    <artifactId>denaCommonAPIModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

Xehetasun gehiago: [Oinarrizko semantika](../semantica/semantica-base/index.md).

---

## dena-common-interop-api

**Biltegia:** [DENA-Euskadi/dena-common-interop-api]({{ repos.common_interop_api_tree }})

**Zer da.** **Interop mezuen** eredua: DENAren eta administrazioen arteko eskaera eta erantzun guztiek partekatzen duten `context` + `payload` egitura, eta erantzunen `status` blokea.

**Zertarako erabiltzen da.** Operatiba bakoitzeko mezuen oinarri gisa. Normalean ez da deklaratu behar: **dena-common-data-api**-rekin batera dator.

```xml
<dependency>
    <groupId>dena.api.common</groupId>
    <artifactId>denaCommonInteropAPIModelClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

---

## dena-common-data-api

**Biltegia:** [DENA-Euskadi/dena-common-data-api]({{ repos.common_data_api_tree }})

**Zer da.** Administrazio batek DENAri itzul diezazkiokeen **datu-moten katalogoa**: espedienteak, jakinarazpenak, ordainketak, hitzorduak, pertsonaren datuak, egiaztagiriak, matrikulak, etab.

**Zertarako erabiltzen da.** [Data-Retrieve](../operativas/data-retrieve.md) batean itzultzen dituzun datuak Javan sortzeko, DENAk espero dituen eremu eta balioekin. Datu-mota bakoitzeko modulu bat dago. Mota bakoitzak bere orria du *Semantika › Data-Retrieve* atalean (adibidez, [Pertsona](../semantica/data-retrieve/data/persona.md)).

Modulu eskuragarriak:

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

**Biltegia:** [DENA-Euskadi/dena-interop-common-data-test]({{ repos.interop_test_tree }})

**Zer da.** **Mock factory**-en bilduma bat: **dena-common-data-api**-ko objektu osoak adibide-datuekin eraikitzen dituzten klaseak.

**Zertarako erabiltzen da.** Zure konektorea datu errealik gabe probatzeko, eta datu-mota bakoitza Javan nola betetzen den ikusteko erreferentzia gisa. Datu-mota bakoitzaren orriak bere factory-a estekatzen du *Testak eta adibideak* atalean.

```xml
<dependency>
    <groupId>dena.test</groupId>
    <artifactId>denaTestCommonDataClasses</artifactId>
    <version>${dena.version}</version>
    <scope>test</scope>
</dependency>
```

```java
// PersonData objektu osoa, test batean erabiltzeko prest
DN00PersonData personData = new DN99DENATestMockObjFactoryForPersonData().create();
```

---

## r01f (Fabric)

**Zer da.** Eusko Jaurlaritzaren oinarrizko garapen-frameworka. DENA liburutegi guztiak haren gainean eraikita daude. Hainbat familiatan banatzen da. DENA liburutegiak erabiltzeko ez duzu bat ere deklaratu behar, marshaller-a izan ezik (ikusi behean):

| Familia | Zer ematen du | Nola iristen da |
|---------|---------------|-----------------|
| `base` | Mota komunak eta JSON marshaller-a | Motak, DENA liburutegi guztiekin. Marshaller-a gehitu egin behar da |
| `security` | Segurtasun-eredua | **dena-common-api**-rekin |
| `businessservices` | REST bezeroa eta Spring/Guice abiarazpena | `denaCommonAPIClasses`-ekin eta bootstrap moduluekin |
| `coreservices` | Zerbitzari aldeko azpiegitura | DENA liburutegiek ez dute erabiltzen |

**Mota komunak.** DENA liburutegiekin batera iristen dira berez. Ereduan ikusiko dituzun motak dira, hala nola `LanguageTexts` (testu eleanitzak), `ContactInfo` (kontaktu-datuak) edo identifikatzaileak (OIDak).

**JSON serializazioa.** DENA objektuak JSON bihurtzen dira eta alderantziz r01f-ren **marshaller**-arekin. Marshaller-a DENAren eredu-liburutegiek ez duten artefaktu bereizi batean dago; beraz, gehitu zure kodean serializatzen baduzu. Testetan ez da behar, **dena-interop-common-data-test**-ekin batera datorrelako.

```xml
<dependency>
    <groupId>r01.fabric.base.objectstreamer</groupId>
    <artifactId>r01fObjectStreamerClasses</artifactId>
    <version>${dena.version}</version>
</dependency>
```

Erabilera:

```java
Marshaller marshaller = MarshallerBuilder
        .findTypesToMarshallAtJavaPackages(DN00AppCodes.API_JAVA_PACKAGE)
        .build();

String json = marshaller.forWriting().toJson(personData);
DN00PersonData irakurria = marshaller.forReading().fromJson(json, DN00PersonData.class);
```

!!! tip "Spring MVC"
    DENA objektuak kontroladore batetik zuzenean itzultzeko, kontsultatu [Inplementazio-gida](../semantica/data-retrieve/guia-implementacion.md).

---

**Ikus, halaber:** [:octicons-arrow-right-24: Kode adibideak](../ejemplos-codigo/index.md) · [:octicons-arrow-right-24: Oinarrizko semantika](../semantica/semantica-base/index.md)

<!-- DENA-DOC-FOOTER -->
---
<sub>DENA Docs v{{ dena.version }} · {{ dena.date }}</sub>
