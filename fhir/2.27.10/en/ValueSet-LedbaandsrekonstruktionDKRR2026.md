# Ledbåndsrekonstruktioner (DKRR) 2026 - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Ledbåndsrekonstruktioner (DKRR) 2026**

## ValueSet: Ledbåndsrekonstruktioner (DKRR) 2026 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/LedbaandsrekonstruktionDKRR2026 | *Version*:2.27.10 |
| Active as of 2026-12-14 | *Computable Name*:LedbaandsrekonstruktionDKRR2026 |

 
Ledbåndsrekonstruktioner (DKRR) 2026 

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
  "id" : "LedbaandsrekonstruktionDKRR2026",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/LedbaandsrekonstruktionDKRR2026",
  "version" : "2.27.10",
  "name" : "LedbaandsrekonstruktionDKRR2026",
  "title" : "Ledbåndsrekonstruktioner (DKRR) 2026",
  "status" : "active",
  "date" : "2026-12-14T00:00:00+01:00",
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
  "description" : "Ledbåndsrekonstruktioner (DKRR) 2026",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/AnatomicalLocations",
      "concept" : [{
        "code" : "pcl",
        "display" : "PCL"
      },
      {
        "code" : "mcl",
        "display" : "MCL"
      },
      {
        "code" : "lcl",
        "display" : "LCL"
      },
      {
        "code" : "plc",
        "display" : "PLC"
      },
      {
        "code" : "all",
        "display" : "ALL"
      }]
    },
    {
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/ProcedureType",
      "concept" : [{
        "code" : "luxation",
        "display" : "Knæluksation"
      },
      {
        "code" : "tractus_tendonesis",
        "display" : "Tractus tendonesis"
      },
      {
        "code" : "internal_brace",
        "display" : "Syntetisk forstærkning/internal brace"
      }]
    }]
  }
}

```
