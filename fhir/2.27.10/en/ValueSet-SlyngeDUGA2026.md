# Slynge (DUGA) 2026 - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Slynge (DUGA) 2026**

## ValueSet: Slynge (DUGA) 2026 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/SlyngeDUGA2026 | *Version*:2.27.10 |
| Active as of 2026-12-01 | *Computable Name*:SlyngeDUGA2026 |

 
Slynge (DUGA) 2026 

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
  "id" : "SlyngeDUGA2026",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/SlyngeDUGA2026",
  "version" : "2.27.10",
  "name" : "SlyngeDUGA2026",
  "title" : "Slynge (DUGA) 2026",
  "status" : "active",
  "date" : "2026-12-01T00:00:00+01:00",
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
  "description" : "Slynge (DUGA) 2026",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/SlyngeDUGA",
      "concept" : [{
        "code" : "TVTExact",
        "display" : "TVT Exact (tidligere Johnson & Johnson)"
      }]
    },
    {
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/GenericValues",
      "concept" : [{
        "code" : "other",
        "display" : "Anden"
      }]
    }]
  }
}

```
