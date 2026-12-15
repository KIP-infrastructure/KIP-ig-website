# Medication name - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Medication name**

## CodeSystem: Medication name 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/MedicationName | *Version*:2.27.10 |
| Active as of 2022-11-18 | *Computable Name*:MedicationName |

 
Medication name 

This Code system is referenced in the definition of the following value sets:

* [Antibiotikaprofylakse (DHR)](ValueSet-AntibiotikaprofylakseDHR.md)
* [Trombolyseprofylakse (DHR)](ValueSet-TrombolyseprofylakseDHR.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "MedicationName",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/MedicationName",
  "version" : "2.27.10",
  "name" : "MedicationName",
  "title" : "Medication name",
  "status" : "active",
  "date" : "2022-11-18T00:00:00+02:00",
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
  "description" : "Medication name",
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 26,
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
    "code" : "abboticin",
    "display" : "Abboticin (J01FA01)",
    "definition" : "Abboticin (J01FA01)"
  },
  {
    "code" : "apixaban",
    "display" : "Apixaban (B01AF02)",
    "definition" : "Apixaban (B01AF02)"
  },
  {
    "code" : "arixtra",
    "display" : "Arixtra (B01AX05)",
    "definition" : "Arixtra (B01AX05)"
  },
  {
    "code" : "axacef",
    "display" : "Axacef (J01DC02)",
    "definition" : "Axacef (J01DC02)"
  },
  {
    "code" : "clindamycin",
    "display" : "Clindamycin",
    "definition" : "Clindamycin"
  },
  {
    "code" : "cloxacillin",
    "display" : "Cloxacillin",
    "definition" : "Cloxacillin"
  },
  {
    "code" : "dicillin",
    "display" : "Dicillin (J01CF01)",
    "definition" : "Dicillin (J01CF01)"
  },
  {
    "code" : "diclosil",
    "display" : "Diclosil (J01CF01)",
    "definition" : "Diclosil (J01CF01)"
  },
  {
    "code" : "ekvacillin",
    "display" : "Ekvacillin (J01CF02)",
    "definition" : "Ekvacillin (J01CF02)"
  },
  {
    "code" : "fragmin",
    "display" : "Fragmin (B01AB04)",
    "definition" : "Fragmin (B01AB04)"
  },
  {
    "code" : "heracillin",
    "display" : "Heracillin (J01CF05)",
    "definition" : "Heracillin (J01CF05)"
  },
  {
    "code" : "hexamycin",
    "display" : "Hexamycin (J01GB03)",
    "definition" : "Hexamycin (J01GB03)"
  },
  {
    "code" : "innohep",
    "display" : "Innohep (B01AB10)",
    "definition" : "Innohep (B01AB10)"
  },
  {
    "code" : "keflex",
    "display" : "Keflex (J01DB01)",
    "definition" : "Keflex (J01DB01)"
  },
  {
    "code" : "keflin",
    "display" : "Keflin (J01DB03)",
    "definition" : "Keflin (J01DB03)"
  },
  {
    "code" : "klexane",
    "display" : "Klexane (B01AB05)",
    "definition" : "Klexane (B01AB05)"
  },
  {
    "code" : "logiparin",
    "display" : "Logiparin (B01AB10)",
    "definition" : "Logiparin (B01AB10)"
  },
  {
    "code" : "lucopenin",
    "display" : "Lucopenin (J01CF03)",
    "definition" : "Lucopenin (J01CF03)"
  },
  {
    "code" : "mandokef",
    "display" : "Mandokef (J01DC03)",
    "definition" : "Mandokef (J01DC03)"
  },
  {
    "code" : "marevan",
    "display" : "Marevan (B01AA03)",
    "definition" : "Marevan (B01AA03)"
  },
  {
    "code" : "noparin",
    "display" : "Noparin (B01AB01)",
    "definition" : "Noparin (B01AB01)"
  },
  {
    "code" : "pradaxa",
    "display" : "Pradaxa (B01AE07)",
    "definition" : "Pradaxa (B01AE07)"
  },
  {
    "code" : "tinzaparin",
    "display" : "Tinzaparin (B01AB10)",
    "definition" : "Tinzaparin (B01AB10)"
  },
  {
    "code" : "xarelto",
    "display" : "Xarelto (B01AF01)",
    "definition" : "Xarelto (B01AF01)"
  },
  {
    "code" : "zinacef",
    "display" : "Zinacef (J01DC02)",
    "definition" : "Zinacef (J01DC02)"
  },
  {
    "code" : "zinnat",
    "display" : "Zinnat (J01DC02)",
    "definition" : "Zinnat (J01DC02)"
  }]
}

```
