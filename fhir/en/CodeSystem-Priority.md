# Prioritering - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Prioritering**

## CodeSystem: Prioritering 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/Priority | *Version*:2.27.10 |
| Active as of 2022-05-31 | *Computable Name*:PriorityCS |

 
Patientens prioriteringsbehov 

This Code system is referenced in the definition of the following value sets:

* [Grad af akut (DHDB)](ValueSet-GradAkutDHDB.md)
* [Type af indgreb (akut/elektiv)](ValueSet-IndgrebPrioritetAkutElektiv.md)
* [Priority](ValueSet-Priority.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "Priority",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/Priority",
  "version" : "2.27.10",
  "name" : "PriorityCS",
  "title" : "Prioritering",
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
  "description" : "Patientens prioriteringsbehov",
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 8,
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
    "code" : "emergency",
    "display" : "Emergency",
    "definition" : "Emergency / Akut / SNOMED-CT: 25876001"
  },
  {
    "code" : "elective",
    "display" : "Elective",
    "definition" : "Elective / Elektiv / SNOMED-CT: 103390000"
  },
  {
    "code" : "hasten",
    "display" : "Hastened",
    "definition" : "Fremskyndet (dage)"
  },
  {
    "code" : "urgent",
    "display" : "Urgent",
    "definition" : "Hastende (timer) / SNOMED-CT: 103391001"
  },
  {
    "code" : "lethal",
    "display" : "Life-threatening",
    "definition" : "Umiddelbart livstruende"
  },
  {
    "code" : "24hrs",
    "display" : "Within 24 hours",
    "definition" : "Indenfor 24 timer"
  },
  {
    "code" : "72hrs",
    "display" : "Within 72 hours",
    "definition" : "Indenfor 72 timer"
  },
  {
    "code" : "14days",
    "display" : "Within 14 days",
    "definition" : "Indenfor 14 dage"
  }]
}

```
