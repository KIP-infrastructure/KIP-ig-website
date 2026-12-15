# Alchohol - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Alchohol**

## CodeSystem: Alchohol 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/Alchohol | *Version*:2.27.10 |
| Active as of 2022-05-31 | *Computable Name*:Alchohol |

 
Healthfactor alchohol 

This Code system is referenced in the definition of the following value sets:

* [Alkohol 0-21](ValueSet-Alkohol021.md)
* [Alkohol 0-10](ValueSet-Alkohol0til10.md)
* [Alkohol - 7/14 genstande per uge](ValueSet-Alkohol714.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "Alchohol",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/Alchohol",
  "version" : "2.27.10",
  "name" : "Alchohol",
  "title" : "Alchohol",
  "status" : "active",
  "date" : "2022-05-31T00:00:00+02:00",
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
  "description" : "Healthfactor alchohol",
  "content" : "complete",
  "count" : 7,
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
    "code" : "0",
    "display" : "0",
    "definition" : "Ingen alkohol"
  },
  {
    "code" : "le7/14",
    "display" : "7/14 genstande eller færre",
    "definition" : "Under eller lig 7/14 genstande per uge (kvinde/mand)"
  },
  {
    "code" : "gt7/14",
    "display" : "OVer 7/14 genstande",
    "definition" : "Over 7/14 genstande per uge (kvinde/mand)"
  },
  {
    "code" : "0-10",
    "display" : "0-10 genstande pr. uge",
    "definition" : "0-10 genstande pr. uge"
  },
  {
    "code" : "gte11",
    "display" : "Over 11 genstande pr. uge",
    "definition" : "Over 11 genstande pr. uge"
  },
  {
    "code" : "1-21",
    "display" : "1-21",
    "definition" : "1-21 genstande per uge"
  },
  {
    "code" : "gt21",
    "display" : ">21",
    "definition" : "Mere end 21 genstande per uge"
  }]
}

```
