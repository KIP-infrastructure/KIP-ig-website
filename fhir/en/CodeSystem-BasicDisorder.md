# Basic disorder - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Basic disorder**

## CodeSystem: Basic disorder 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/CodeSystem/BasicDisorder | *Version*:2.27.10 |
| Active as of 2022-07-04 | *Computable Name*:BasicDisorder |

 
Basic disorder 

This Code system is referenced in the definition of the following value sets:

* [Artritis (DSR)](ValueSet-ArtritisDSR.md)
* [Artrosefølge (DSR)](ValueSet-ArtrosefoelgeDSR.md)
* [Caputnekrose (DSR)](ValueSet-CaputnekroseDSR.md)
* [Grundlidelse [DHR]](ValueSet-GrundlidelseDHR.md)
* [Grundlidelse [DHR] 2026-07](ValueSet-GrundlidelseDHR-2026-07.md)
* [Grundlidelse (DKR)](ValueSet-GrundlidelseDKR.md)
* [Grundlidelse (DSR)](ValueSet-GrundlidelseDSR.md)
* [Komplikationer, peroperative (DKR)](ValueSet-KomplikationerPeroperativeDKR.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "BasicDisorder",
  "url" : "https://kip.rkkp.dk/fhir/CodeSystem/BasicDisorder",
  "version" : "2.27.10",
  "name" : "BasicDisorder",
  "title" : "Basic disorder",
  "status" : "active",
  "date" : "2022-07-04T00:00:00+02:00",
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
  "description" : "Basic disorder",
  "content" : "complete",
  "count" : 32,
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
    "code" : "arthrosis",
    "display" : "Artrose",
    "definition" : "Artrose",
    "concept" : [{
      "code" : "secondary_arthrosis",
      "display" : "Sekundær artrose",
      "definition" : "Sekundær artrose"
    },
    {
      "code" : "instability",
      "display" : "Instabilitet",
      "definition" : "Instabilitet"
    }]
  },
  {
    "code" : "fracture",
    "display" : "Fraktur",
    "definition" : "Fraktur",
    "concept" : [{
      "code" : "fracture_tibia",
      "display" : "Tibiafraktur",
      "definition" : "Tibiafraktur"
    },
    {
      "code" : "fresh_fracture_tibia_condyle",
      "display" : "Frisk tibiakondylfraktur",
      "definition" : "Frisk tibiakondylfraktur"
    },
    {
      "code" : "fracture_tibia_condyle",
      "display" : "Følger efter tibiakondylfraktur",
      "definition" : "Følger efter tibiakondylfraktur"
    },
    {
      "code" : "fracture_femur",
      "display" : "Femurfraktur",
      "definition" : "Femurfraktur"
    },
    {
      "code" : "fresh_fracture_femoral_condyle",
      "display" : "Frisk femurkondylfraktur",
      "definition" : "Frisk femurkondylfraktur"
    },
    {
      "code" : "fracture_femoral_condyle",
      "display" : "Følger efter tibiakondylfraktur",
      "definition" : "Følger efter tibiakondylfraktur"
    },
    {
      "code" : "fracture_patella",
      "display" : "Følger efter patellafraktur",
      "definition" : "Følger efter patellafraktur"
    }]
  },
  {
    "code" : "femoral_fracture",
    "display" : "Femoral fracture",
    "definition" : "Femoral fracture",
    "concept" : [{
      "code" : "femoral_no_operation",
      "display" : "Prox femurfraktur: uden OP (tidl ostesyntese eller hemi)",
      "definition" : "Prox femurfraktur: uden OP (tidl ostesyntese eller hemi)"
    },
    {
      "code" : "femoral_previous_operation",
      "display" : "Prox femurfraktur: uden OP (tidl ostesyntese eller hemi)",
      "definition" : "Prox femurfraktur: med tidl. OP (osteosyntese eller hemi)"
    }]
  },
  {
    "code" : "acetabulum_fracture",
    "display" : "Acetabulumfraktur",
    "definition" : "Acetabulumfraktur"
  },
  {
    "code" : "hip_dislocation",
    "display" : "Hofteluksation",
    "definition" : "Hofteluksation",
    "concept" : [{
      "code" : "traumatic",
      "display" : "Traumatisk",
      "definition" : "Traumatisk hofteluksation"
    },
    {
      "code" : "congenital",
      "display" : "Kongenit",
      "definition" : "Kongenit hofteluksation"
    }]
  },
  {
    "code" : "caputnecrosis",
    "display" : "Caputnekrose",
    "definition" : "Caputnekrose"
  },
  {
    "code" : "osteonecrosis",
    "display" : "Osteonekrose",
    "definition" : "Osteonekrose"
  },
  {
    "code" : "arthritis",
    "display" : "Artrit",
    "definition" : "Artrit",
    "concept" : [{
      "code" : "rheumatoid",
      "display" : "Reumatoid",
      "definition" : "Reumatoid artrit"
    },
    {
      "code" : "other_arthritis",
      "display" : "Anden",
      "definition" : "Anden artrit"
    }]
  },
  {
    "code" : "mb_bechterew",
    "display" : "Mb. Bechterew",
    "definition" : "Mb. Bechterew"
  },
  {
    "code" : "mb_calve_legg_perthes",
    "display" : "Mb. Calvé-Legg-Perthes",
    "definition" : "Mb. Calvé-Legg-Perthes"
  },
  {
    "code" : "epiphysiolysis",
    "display" : "Epifysiolyse",
    "definition" : "Epifysiolyse"
  },
  {
    "code" : "acetabulum_dysplasia",
    "display" : "Acetabulumdysplasi",
    "definition" : "Acetabulumdysplasi"
  },
  {
    "code" : "primary_tumor",
    "display" : "Primær tumor",
    "definition" : "Primær tumor"
  },
  {
    "code" : "metastases",
    "display" : "Metastaser",
    "definition" : "Metastaser"
  },
  {
    "code" : "cuff_rupture",
    "display" : "Flersenet rotator cuff ruptur uden degenerative forandringer",
    "definition" : "Flersenet rotator cuff ruptur uden degenerative forandringer"
  },
  {
    "code" : "cuff_rupture_degenerative",
    "display" : "Cuff artopati (Flersenet rotator cuff ruptur med degenerative forandringer)",
    "definition" : "Cuff artopati (Flersenet rotator cuff ruptur med degenerative forandringer)"
  },
  {
    "code" : "hemophilia",
    "display" : "Hæmofili",
    "definition" : "Hæmofili"
  }]
}

```
