# Disease localization - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Disease localization**

## CodeSystem: Disease localization 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/DiseaseLocalization | *Version*:2.27.10 |
| Active as of 2022-06-07 | *Computable Name*:DiseaseLocalization |

 
Disease localization 

This Code system is referenced in the definition of the following value sets:

* [Sygdomsudbredelse i lymfe områder](ValueSet-LokationLymphomas.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "DiseaseLocalization",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/DiseaseLocalization",
  "version" : "2.27.10",
  "name" : "DiseaseLocalization",
  "title" : "Disease localization",
  "status" : "active",
  "date" : "2022-06-07T00:00:00+02:00",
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
  "description" : "Disease localization",
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 4,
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
    "code" : "nodal",
    "display" : "Nodal",
    "definition" : "Only nodal / Kun nodalt",
    "concept" : [{
      "code" : "nodal_extranodal",
      "display" : "Primary nodal, secondary extranodal",
      "definition" : "Primary nodal, secondary extranodal / Primært nodal, sekundært ekstranodalt"
    }]
  },
  {
    "code" : "extranodel",
    "display" : "Extranodal",
    "definition" : "Only extranodal / Kun ekstranodalt",
    "concept" : [{
      "code" : "extranodal_nodal",
      "display" : "Primary extranodal, secondary nodal",
      "definition" : "Primary extranodal, secondary nodal / Primært ekstranodalt, sekundært nodalt"
    }]
  }]
}

```
