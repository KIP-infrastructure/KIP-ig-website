# Operative adgang (DHR) - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Operative adgang (DHR)**

## ValueSet: Operative adgang (DHR) 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/OperativeAdgangDHR | *Version*:2.27.10 |
| Active as of 2022-11-15 | *Computable Name*:OperativeAdgangDHR |

 
Operative adgang (DHR) 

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
  "id" : "OperativeAdgangDHR",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/OperativeAdgangDHR",
  "version" : "2.27.10",
  "name" : "OperativeAdgangDHR",
  "title" : "Operative adgang (DHR)",
  "status" : "active",
  "date" : "2022-11-15T00:00:00+02:00",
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
  "description" : "Operative adgang (DHR)",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/GenericValues",
      "concept" : [{
        "code" : "posterior_approach",
        "display" : "Bagre adgang"
      },
      {
        "code" : "anterior_approach",
        "display" : "Forreste adgang"
      },
      {
        "code" : "lateral_approach",
        "display" : "Lateral adgang"
      },
      {
        "code" : "other",
        "display" : "Andet"
      }]
    }]
  }
}

```
