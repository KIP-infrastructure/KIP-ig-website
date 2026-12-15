# Operation - aktuel (DKRR) 2026 - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Operation - aktuel (DKRR) 2026**

## ValueSet: Operation - aktuel (DKRR) 2026 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/OperationerAktuelDKRR2026 | *Version*:2.27.10 |
| Active as of 2026-12-14 | *Computable Name*:OperationerAktuelDKRR2026 |

 
Operation - aktuel (DKRR) 2026 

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
  "id" : "OperationerAktuelDKRR2026",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/OperationerAktuelDKRR2026",
  "version" : "2.27.10",
  "name" : "OperationerAktuelDKRR2026",
  "title" : "Operation - aktuel (DKRR) 2026",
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
  "description" : "Operation - aktuel (DKRR) 2026",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/OperationType",
      "concept" : [{
        "code" : "primary",
        "display" : "Primær rekonstruktion af forreste korsbånd"
      },
      {
        "code" : "revision",
        "display" : "Revisionsrekonstruktion"
      }]
    }]
  }
}

```
