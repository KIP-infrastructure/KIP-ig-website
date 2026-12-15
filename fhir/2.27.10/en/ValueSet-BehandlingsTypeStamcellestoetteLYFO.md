# Behandlingsttype - Stamcellestøtte (LYFO) - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Behandlingsttype - Stamcellestøtte (LYFO)**

## ValueSet: Behandlingsttype - Stamcellestøtte (LYFO) 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/BehandlingsTypeStamcellestoetteLYFO | *Version*:2.27.10 |
| Active as of 2022-07-18 | *Computable Name*:BehandlingsTypeStamcellestoetteLYFO |

 
Behandlingsttype - Stamcellestøtte (LYFO) 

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
  "id" : "BehandlingsTypeStamcellestoetteLYFO",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/BehandlingsTypeStamcellestoetteLYFO",
  "version" : "2.27.10",
  "name" : "BehandlingsTypeStamcellestoetteLYFO",
  "title" : "Behandlingsttype - Stamcellestøtte (LYFO)",
  "status" : "active",
  "date" : "2022-07-18T00:00:00+02:00",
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
  "description" : "Behandlingsttype - Stamcellestøtte (LYFO)",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/SKS",
      "concept" : [{
        "code" : "BWHA310",
        "display" : "BEAM"
      }]
    },
    {
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/ATC",
      "concept" : [{
        "code" : "L01AD01",
        "display" : "BCNU-thiotepa"
      }]
    },
    {
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/GenericValues",
      "concept" : [{
        "code" : "other",
        "display" : "Andet"
      }]
    }]
  }
}

```
