# semver-patch - KIP Infrastructure v2.27.6

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **semver-patch**

## SearchParameter: semver-patch 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/SearchParameter/semver-patch | *Version*:2.27.6 |
| Active as of 2026-12-15 | *Computable Name*:semver-patch |

 
Patch version number extracted from version field. 



## Resource Content

```json
{
  "resourceType" : "SearchParameter",
  "id" : "semver-patch",
  "url" : "https://kip.rkkp.dk/fhir/SearchParameter/semver-patch",
  "version" : "2.27.6",
  "name" : "semver-patch",
  "status" : "active",
  "date" : "2026-12-15T10:38:23+00:00",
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
  "description" : "Patch version number extracted from version field.",
  "code" : "semver-patch",
  "base" : ["StructureDefinition",
  "ValueSet",
  "CodeSystem",
  "ImplementationGuide"],
  "type" : "number",
  "expression" : "version.split('.')[2].toInteger()"
}

```
