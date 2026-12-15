# Mors Diagnosekode - Socialt (DNSL) - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Mors Diagnosekode - Socialt (DNSL)**

## ValueSet: Mors Diagnosekode - Socialt (DNSL) 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/MorsDiagnoseSocialtDNSL | *Version*:2.27.10 |
| Active as of 2024-01-10 | *Computable Name*:MorsDiagnoseSocialtDNSL |

 
Mors Diagnosekode - Socialt (DNSL) 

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
  "id" : "MorsDiagnoseSocialtDNSL",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/MorsDiagnoseSocialtDNSL",
  "version" : "2.27.10",
  "name" : "MorsDiagnoseSocialtDNSL",
  "title" : "Mors Diagnosekode - Socialt (DNSL)",
  "status" : "active",
  "date" : "2024-01-10T00:00:00+02:00",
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
  "description" : "Mors Diagnosekode - Socialt (DNSL)",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/MorsDiagnosekoder",
      "concept" : [{
        "code" : "DN199",
        "display" : "DN199: Uræmi uden specifikation"
      },
      {
        "code" : "DZ915",
        "display" : "DZ915: Selvpåført skade"
      }]
    }]
  }
}

```
