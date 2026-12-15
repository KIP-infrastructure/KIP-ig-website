# Strålebehandlingens mål - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Strålebehandlingens mål**

## ValueSet: Strålebehandlingens mål 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/StraalebehandlingMaal | *Version*:2.27.10 |
| Active as of 2022-05-16 | *Computable Name*:StraalebehandlingMaal |

 
Alle mål for strålebehandling 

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
  "id" : "StraalebehandlingMaal",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/StraalebehandlingMaal",
  "version" : "2.27.10",
  "name" : "StraalebehandlingMaal",
  "title" : "Strålebehandlingens mål",
  "status" : "active",
  "date" : "2022-05-16T00:00:00+02:00",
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
  "description" : "Alle mål for strålebehandling",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/RadiationTherapyTarget",
      "concept" : [{
        "code" : "primarytumor",
        "display" : "Primær tumor"
      },
      {
        "code" : "bonemetastases",
        "display" : "Knoglemetastase"
      },
      {
        "code" : "cns",
        "display" : "CNS"
      },
      {
        "code" : "other",
        "display" : "Anden/Ikke specificeret"
      }]
    }]
  }
}

```
