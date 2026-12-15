# DHD eksklusionskriterier - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **DHD eksklusionskriterier**

## CodeSystem: DHD eksklusionskriterier 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/DHDeksklusionskriterie | *Version*:2.27.10 |
| Active as of 2022-06-22 | *Computable Name*:DHDeksklusionskriterieCS |

 
Patienten skal ikke indberettes til DHD, fordi patienten opfylder et af følgende eksklusionskriterier. 

This Code system is referenced in the definition of the following value sets:

* [DHD eksklusionskriterie](ValueSet-DHDeksklusionskriterie.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "DHDeksklusionskriterie",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/DHDeksklusionskriterie",
  "version" : "2.27.10",
  "name" : "DHDeksklusionskriterieCS",
  "title" : "DHD eksklusionskriterier",
  "status" : "active",
  "date" : "2022-06-22T00:00:00+02:00",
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
  "description" : "Patienten skal ikke indberettes til DHD, fordi patienten opfylder et af følgende eksklusionskriterier.",
  "content" : "fragment",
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
    "code" : "DHDA1",
    "display" : "A1",
    "definition" : "A1: Patienten har tidligere kendt og korrekt diagnosticeret og behandlet hjertesvigt"
  },
  {
    "code" : "DHDA2",
    "display" : "A2",
    "definition" : "A2: Patienter med akut myokardieinfarkt (AMI) med nedsat ejection fraction (EF/LVEF), hvor AMI er A-diagnosen"
  },
  {
    "code" : "DHDA3",
    "display" : "A3",
    "definition" : "A3: Patienten har ikke korrigerbar strukturel hjertesygdom og deraf følgende hjertesvigt"
  },
  {
    "code" : "DHDA4",
    "display" : "A4",
    "definition" : "A4: Primær årsag til hjertesvigt er hjerteklapsygdom og deraf følgende hjertesvigt"
  },
  {
    "code" : "DHDA5",
    "display" : "A5",
    "definition" : "A5: Primær årsag til hjertesvigt er hurtig hjerteryme (ofte atrieflimren) (kræver kardiologisk vurdering)"
  },
  {
    "code" : "DHDA6",
    "display" : "A6",
    "definition" : "A6: Patienten har cor pulmunale"
  },
  {
    "code" : "DHDA7",
    "display" : "A7",
    "definition" : "A7: Patienten har isoleret højresidig hjertesvigt"
  },
  {
    "code" : "DHDA8",
    "display" : "A8",
    "definition" : "A8: Patienten har gået hos privatpraktiserende speciallæge i kardiologi og er blevet diagnosticeret og behandlet hos denne"
  },
  {
    "code" : "DHDA9",
    "display" : "A9",
    "definition" : "A9: A-diagnose er ikke hjertesvigt"
  },
  {
    "code" : "DHDA10",
    "display" : "A10",
    "definition" : "A10: Patientforløb flyttet i KIP til behandlingsansvarlig afd"
  }]
}

```
