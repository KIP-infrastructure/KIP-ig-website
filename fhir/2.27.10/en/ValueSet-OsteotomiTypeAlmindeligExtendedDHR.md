# Osteotomi type - Almindelig/Extended (DHR) - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Osteotomi type - Almindelig/Extended (DHR)**

## ValueSet: Osteotomi type - Almindelig/Extended (DHR) 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/OsteotomiTypeAlmindeligExtendedDHR | *Version*:2.27.10 |
| Active as of 2022-11-07 | *Computable Name*:OsteotomiTypeAlmindeligExtendedDHR |

 
Osteotomi type - Almindelig/Extended (DHR) 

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
  "id" : "OsteotomiTypeAlmindeligExtendedDHR",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/OsteotomiTypeAlmindeligExtendedDHR",
  "version" : "2.27.10",
  "name" : "OsteotomiTypeAlmindeligExtendedDHR",
  "title" : "Osteotomi type - Almindelig/Extended (DHR)",
  "status" : "active",
  "date" : "2022-11-07T00:00:00+02:00",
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
  "description" : "Osteotomi type - Almindelig/Extended (DHR)",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/ImplantComponents",
      "concept" : [{
        "code" : "ordninary",
        "display" : "Almindelig"
      },
      {
        "code" : "extended",
        "display" : "Extended"
      }]
    }]
  }
}

```
