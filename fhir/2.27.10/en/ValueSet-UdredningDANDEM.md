# Udredning (DANDEM) - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Udredning (DANDEM)**

## ValueSet: Udredning (DANDEM) 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/ValueSet/UdredningDANDEM | *Version*:2.27.10 |
| Active as of 2022-07-19 | *Computable Name*:UdredningDANDEM |

 
Udredning (DANDEM) 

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
  "id" : "UdredningDANDEM",
  "url" : "https://kip.rkkp.dk/fhir/ValueSet/UdredningDANDEM",
  "version" : "2.27.10",
  "name" : "UdredningDANDEM",
  "title" : "Udredning (DANDEM)",
  "status" : "active",
  "date" : "2022-07-19T00:00:00+02:00",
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
  "description" : "Udredning (DANDEM)",
  "compose" : {
    "include" : [{
      "system" : "https://kip.rkkp.dk/fhir/CodeSystem/AssessmentType",
      "concept" : [{
        "code" : "primary_dementia_assessment",
        "display" : "Primær demensudredning, henvist direkte"
      },
      {
        "code" : "second_opinion",
        "display" : "Second opinion"
      },
      {
        "code" : "referred_again_behavioral_problems",
        "display" : "Genhenvist pga. adfærdsforstyrrelser og har sikker diagnose"
      },
      {
        "code" : "referred_again_dementia_treatment",
        "display" : "Genhenvist pga. demensbehandling og har en sikker diagnose"
      },
      {
        "code" : "revisited_primary_assessment",
        "display" : "Omvisiteret fritvalgspatient til primær udredning"
      },
      {
        "code" : "no_wish_for_assessment",
        "display" : "Patient ønsker ikke yderligere undersøgelser"
      }]
    }]
  }
}

```
