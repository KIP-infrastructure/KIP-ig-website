# ValueSetLatest - KIP Infrastructure v2.27.10

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **ValueSetLatest**

## SearchParameter: ValueSetLatest 

| | |
| :--- | :--- |
| *Official URL*:https://kip.rkkp.dk/fhir/SearchParameter/ValueSetLatest | *Version*:2.27.10 |
| Active as of 2026-12-15 | *Computable Name*:ValueSetLatest |

 
Search ValueSet for 'latest' extension 



## Resource Content

```json
{
  "resourceType" : "SearchParameter",
  "id" : "ValueSetLatest",
  "url" : "https://kip.rkkp.dk/fhir/SearchParameter/ValueSetLatest",
  "version" : "2.27.10",
  "name" : "ValueSetLatest",
  "status" : "active",
  "date" : "2026-12-15T12:43:35+00:00",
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
  "description" : "Search ValueSet for 'latest' extension",
  "code" : "latest",
  "base" : ["ValueSet"],
  "type" : "token",
  "expression" : "ValueSet.extension.where(url='latest').value",
  "comparator" : ["eq"]
}

```
