# Scandinavian Stroke Scale (SSS) - Walk - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Scandinavian Stroke Scale (SSS) - Walk**

## CodeSystem: Scandinavian Stroke Scale (SSS) - Walk 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/SSSWalk | *Version*:2.27.10 |
| Active as of 2022-06-23 | *Computable Name*:SSSWalk |

 
Scandinavian Stroke Scale (SSS) - Walk: Hvis patienten ikke kan gå, bedømmes om patienten kan sidde oprejst på sengekanten uden at støtte hænderne (3) eller ikke (0). 

This Code system is referenced in the definition of the following value sets:

* [Scandinavian Stroke Scale - Gang](ValueSet-SSSGang.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "SSSWalk",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/SSSWalk",
  "version" : "2.27.10",
  "name" : "SSSWalk",
  "title" : "Scandinavian Stroke Scale (SSS) - Walk",
  "status" : "active",
  "date" : "2022-06-23T00:00:00+02:00",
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
  "description" : "Scandinavian Stroke Scale (SSS) - Walk: Hvis patienten ikke kan gå, bedømmes om patienten kan sidde oprejst på sengekanten uden at støtte hænderne (3) eller ikke (0).",
  "content" : "complete",
  "count" : 5,
  "property" : [{
    "code" : "comment",
    "uri" : "http://hl7.org/fhir/concept-properties#comment",
    "description" : "A string that provides additional detail pertinent to the use or understanding of the concept",
    "type" : "string"
  },
  {
    "code" : "effectiveDate",
    "uri" : "http://hl7.org/fhir/concept-properties#effectiveDate",
    "description" : "The date at which the concept status was last changed",
    "type" : "dateTime"
  },
  {
    "code" : "status",
    "uri" : "http://hl7.org/fhir/concept-properties#status",
    "description" : "A code that indicates the status of the concept. Typical values are active, experimental, deprecated, and retired",
    "type" : "code"
  },
  {
    "code" : "inactive",
    "uri" : "http://hl7.org/fhir/concept-properties#inactive",
    "description" : "True if the concept is not considered active - e.g. not a valid concept any more. Property type is boolean, default value is false. Note that the status property may also be used to indicate that a concept is inactive",
    "type" : "boolean"
  }],
  "concept" : [{
    "code" : "12",
    "display" : "12",
    "definition" : "Pt. kan gå mindst 5 m uden hjælpemidler."
  },
  {
    "code" : "9",
    "display" : "9",
    "definition" : "Pt. kan gå mindst 5 m med hjælpemidler."
  },
  {
    "code" : "6",
    "display" : "6",
    "definition" : "Pt. kan gå mindst 5 m med personstøtte."
  },
  {
    "code" : "3",
    "display" : "3",
    "definition" : "Pt. kan sidde uden støtte."
  },
  {
    "code" : "0",
    "display" : "0",
    "definition" : "Sengebunden eller i kørestol med støtte."
  }]
}

```
