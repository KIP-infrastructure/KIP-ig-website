# Tackernavn; Absorberbare tackers (DHDB) - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Tackernavn; Absorberbare tackers (DHDB)**

## ValueSet: Tackernavn; Absorberbare tackers (DHDB) 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/TackernavnAbsorberbarDHDB | *Version*:2.27.10 |
| Active as of 2022-07-20 | *Computable Name*:TackernavnAbsorberbarDHDB |

 
Tackernavn; Absorberbare tackers (DHDB) 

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
  "id" : "TackernavnAbsorberbarDHDB",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/TackernavnAbsorberbarDHDB",
  "version" : "2.27.10",
  "name" : "TackernavnAbsorberbarDHDB",
  "title" : "Tackernavn; Absorberbare tackers (DHDB)",
  "status" : "active",
  "date" : "2022-07-20T00:00:00+02:00",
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
  "description" : "Tackernavn; Absorberbare tackers (DHDB)",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/MedicalFixationClosing",
      "concept" : [{
        "code" : "absorbatack",
        "display" : "Absorbatack"
      },
      {
        "code" : "optifix",
        "display" : "Optifix"
      },
      {
        "code" : "reliatack",
        "display" : "Reliatack"
      },
      {
        "code" : "securestrap",
        "display" : "Securestrap"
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
