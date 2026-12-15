# Slynge - Urogynækologi (DUGA) - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Slynge - Urogynækologi (DUGA)**

## CodeSystem: Slynge - Urogynækologi (DUGA) 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/SlyngeDUGA | *Version*:2.27.10 |
| Active as of 2026-12-01 | *Computable Name*:SlyngeDUGACS |

 
Slynge - Urogynækologi (DUGA) 

This Code system is referenced in the definition of the following value sets:

* [Slynge (DUGA)](ValueSet-SlyngeDUGA.md)
* [Slynge (DUGA) 2026](ValueSet-SlyngeDUGA2026.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "SlyngeDUGA",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/SlyngeDUGA",
  "version" : "2.27.10",
  "name" : "SlyngeDUGACS",
  "title" : "Slynge - Urogynækologi (DUGA)",
  "status" : "active",
  "date" : "2026-12-01T00:00:00+01:00",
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
  "description" : "Slynge - Urogynækologi (DUGA)",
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
    "code" : "Bard",
    "display" : "Bard",
    "definition" : "Bard"
  },
  {
    "code" : "BostonScientific",
    "display" : "Boston Scientific",
    "definition" : "Boston Scientific"
  },
  {
    "code" : "Cousin",
    "display" : "Cousin",
    "definition" : "Cousin"
  },
  {
    "code" : "johnson&johnson",
    "display" : "Johnson & Johnson",
    "definition" : "Johnson & Johnson"
  },
  {
    "code" : "TVTExact",
    "display" : "TVT Exact (tidligere Johnson & Johnson)",
    "definition" : "TVT Exact (tidligere Johnson & Johnson)"
  }]
}

```
