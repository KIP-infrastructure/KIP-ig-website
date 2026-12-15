# Raymond-Roy occlusion Classification (RROC), incl. modified classification (MRRC) - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Raymond-Roy occlusion Classification (RROC), incl. modified classification (MRRC)**

## CodeSystem: Raymond-Roy occlusion Classification (RROC), incl. modified classification (MRRC) 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/RaymondRoyClassification | *Version*:2.27.10 |
| Active as of 2022-06-29 | *Computable Name*:RaymondRoyClassification |

 
Raymond-Roy occlusion Classification (RROC), incl. modified classification (MRRC); Link: https://radiopaedia.org/articles/raymondroy-occlusion-classification-of-intracranial-aneurysms-1 

This Code system is referenced in the definition of the following value sets:

* [Modified Raymond-Roy klassifikation (MRRC)](ValueSet-ModifiedRaymondRoyKlassification.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "RaymondRoyClassification",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/RaymondRoyClassification",
  "version" : "2.27.10",
  "name" : "RaymondRoyClassification",
  "title" : "Raymond-Roy occlusion Classification (RROC), incl. modified classification (MRRC)",
  "status" : "active",
  "date" : "2022-06-29T00:00:00+02:00",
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
  "description" : "Raymond-Roy occlusion Classification (RROC), incl. modified classification (MRRC); Link: https://radiopaedia.org/articles/raymondroy-occlusion-classification-of-intracranial-aneurysms-1",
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
    "code" : "classi",
    "display" : "Class I",
    "definition" : "Class I: Complete obliteration"
  },
  {
    "code" : "classii",
    "display" : "Class II",
    "definition" : "Class II: Residual neck"
  },
  {
    "code" : "classiii",
    "display" : "Class III",
    "definition" : "Class III: residual aneurysm (only in RROC)",
    "concept" : [{
      "code" : "classiiia",
      "display" : "Class IIIa",
      "definition" : "Class IIIa: Contrast opacification within the coil interstices of a residual aneurysm (only in MRRC)"
    },
    {
      "code" : "classiiib",
      "display" : "Class IIIb",
      "definition" : "Class IIIb: contrast opacification outside the coil interstices, along the residual aneurysm wall (only in MRRC)"
    }]
  }]
}

```
