# Marital status / Living with others - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Marital status / Living with others**

## CodeSystem: Marital status / Living with others 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/MaritalStatus | *Version*:2.27.10 |
| Active as of 2022-06-21 | *Computable Name*:MaritalStatus |

 
Marital status / Living with others 

This Code system is referenced in the definition of the following value sets:

* [Boligform](ValueSet-Boligform.md)
* [Civilstand [DAP]](ValueSet-CivilstandDAP.md)
* [Civilstatus (RETSPSYK)](ValueSet-CivilstatusRETSPSYK.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "MaritalStatus",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/MaritalStatus",
  "version" : "2.27.10",
  "name" : "MaritalStatus",
  "title" : "Marital status / Living with others",
  "status" : "active",
  "date" : "2022-06-21T00:00:00+02:00",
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
  "description" : "Marital status / Living with others",
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 10,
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
    "code" : "unmarried",
    "display" : "Ugift",
    "definition" : "Ugift"
  },
  {
    "code" : "married",
    "display" : "Gift",
    "definition" : "Gift"
  },
  {
    "code" : "married_child",
    "display" : "Gift med børn",
    "definition" : "Gift med børn"
  },
  {
    "code" : "widowhood",
    "display" : "Enkestand",
    "definition" : "Enkestand"
  },
  {
    "code" : "divorced",
    "display" : "Fraskilt",
    "definition" : "Fraskilt"
  },
  {
    "code" : "cohabitant",
    "display" : "Samboende",
    "definition" : "Samboende"
  },
  {
    "code" : "livingalone",
    "display" : "Bor alene",
    "definition" : "Bor alene"
  },
  {
    "code" : "livingalone_child",
    "display" : "Bor alene med børn",
    "definition" : "Bor alene med børn"
  },
  {
    "code" : "living_parents",
    "display" : "Living with parents",
    "definition" : "Living with parents / Bor med forældre"
  },
  {
    "code" : "other",
    "display" : "Andet",
    "definition" : "Andet"
  }]
}

```
