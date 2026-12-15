# Operationspåklædning [DHR] - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Operationspåklædning [DHR]**

## ValueSet: Operationspåklædning [DHR] 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/OperationspaaklaedningDHR | *Version*:2.27.10 |
| Active as of 2022-07-06 | *Computable Name*:OperationspaaklaedningDHR |

 
Operationspåklædning [DHR] 

 **References** 

This value set is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "OperationspaaklaedningDHR",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/OperationspaaklaedningDHR",
  "version" : "2.27.10",
  "name" : "OperationspaaklaedningDHR",
  "title" : "Operationspåklædning [DHR]",
  "status" : "active",
  "date" : "2022-07-06T00:00:00+02:00",
  "publisher" : "Sundhedsvæsenets Kvalitetsinstitut with Trifork Digital Health A/S",
  "contact" : [{
    "name" : "Sundhedsvæsenets Kvalitetsinstitut with Trifork Digital Health A/S",
    "telecom" : [{
      "system" : "url",
      "value" : "https://trifork.com"
    },
    {
      "system" : "email",
      "value" : "rbk@trifork.com"
    }]
  }],
  "description" : "Operationspåklædning [DHR]",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/GenericValues",
      "concept" : [{
        "code" : "none",
        "display" : "Ingen hjelm"
      }]
    },
    {
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/SurgicalAttire",
      "concept" : [{
        "code" : "without_venting",
        "display" : "Hjelm u/udluftning"
      },
      {
        "code" : "with_venting",
        "display" : "Hjelm m/udluftning"
      }]
    }]
  }
}

```
