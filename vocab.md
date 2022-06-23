# JsonLD vocabulary of CDS-M #

The list of the most important concepts:
* [specification](https://github.com/CDSM-WG/CDS-M/wiki/vocab#specification)
* [meta data](https://github.com/CDSM-WG/CDS-M/wiki/vocab#meta-data)
* [use case](https://github.com/CDSM-WG/CDS-M/wiki/vocab#use-case)
* [standard](https://github.com/CDSM-WG/CDS-M/wiki/vocab#standard)
* [contract part](https://github.com/CDSM-WG/CDS-M/wiki/vocab#contract-part)
* [term or condition](https://github.com/CDSM-WG/CDS-M/wiki/vocab#term-or-condition)
* [transport condition](https://github.com/CDSM-WG/CDS-M/wiki/vocab#transport-condition)
* [processing condition](https://github.com/CDSM-WG/CDS-M/wiki/vocab#processing-condition)
* [archive condition](https://github.com/CDSM-WG/CDS-M/wiki/vocab#archive-condition)

## specification
**Definition**: The specification specifies all known dimensions of data exchange. The contract parts, the technical parts, the conditions for transport, processing and archiving, but specifies also the scores on personal aspects and interoperability.   

```jsonld
{
  "@context": { 
	"@vocab": "https://github.com/CDSM-WG/CDS-M/wiki/vocab"
	"@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#specification",
	"@type": "specification",
	"metaData": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#meta-data" },
	"useCases": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#use-case", "@container": ["@set" ] },
	"standards": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#standard", "@container": ["@set" ] },
	"contractParts": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#contract-part", "@container": ["@set" ] },
	"termsAndConditions": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#term-or-condition", "@container": ["@set" ] },
	"transport": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#transport-condition", "@container": ["@set" ] },
	"processing": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#processing-condition", "@container": ["@set" ] },
	"archive": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#archive-condition", "@container": ["@set" ] }
  }
}
```

## meta data
**Definition**: contains the data related to the contract itself, like who's involved, what are their roles and when is the contract valid.  
**Attributes**:  
| name | type | explanation | 
|---|---|---|
| specificationVersion | string | the version number of this instance of a specification<br>first number = use case selection<br>second = ict configuration<br>third = contract configuration |
| contractors | | |
| roles | | | 
| startValidity | | |
| endValidity | | | 

```jsonld
{
  "@context": { 
	"@vocab": "https://github.com/CDSM-WG/CDS-M/wiki/vocab"
	"@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#meta-data",
	"@type": "metaData",
        "specificationVersion": { "@id": "http://purl.org/dc/terms/hasVersion" },
        "contractors": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#contractor", "@container": "@list" },
        "roles": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#roles", "@container": "@list" }
  }
}
``` 

## use case
**Definition**:  
**Attributes**:  

## standard
**Definition**:  
**Attributes**:  

## contract part
**Definition**:  
**Attributes**:  

## term or condition
**Definition**:  
**Attributes**:  

## transport condition
**Definition**:  
**Attributes**:  

## processing condition
**Definition**:  
**Attributes**:  

## archive condition
**Definition**:  
**Attributes**:  

## contractor
**Definition**:  
**Type**: text
