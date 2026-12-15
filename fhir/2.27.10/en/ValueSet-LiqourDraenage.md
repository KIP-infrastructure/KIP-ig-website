# Liqour drænage - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Liqour drænage**

## ValueSet: Liqour drænage 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/LiqourDraenage | *Version*:2.27.10 |
| Active as of 2026-12-14 | *Computable Name*:LiqourDraenage |

 
Liqour drænage 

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
  "id" : "LiqourDraenage",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/LiqourDraenage",
  "version" : "2.27.10",
  "name" : "LiqourDraenage",
  "title" : "Liqour drænage",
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
  "description" : "Liqour drænage",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/LiquorDrain",
      "concept" : [{
        "code" : "VentricularDrain",
        "display" : "Ventrikulært dræn"
      },
      {
        "code" : "PermanentShunt",
        "display" : "Permanent dræn"
      },
      {
        "code" : "LumbarDrain",
        "display" : "Lumbalt dræn"
      }]
    }]
  }
}

```
