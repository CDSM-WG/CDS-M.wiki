# JsonLD vocabulary of CDS-M #

The list of the most important concepts:
* [specification](https://github.com/CDSM-WG/CDS-M/wiki/vocab#specification)
* [meta data](https://github.com/CDSM-WG/CDS-M/wiki/vocab#meta-data)
* [use case](https://github.com/CDSM-WG/CDS-M/wiki/vocab#use-case)
* [standard](https://github.com/CDSM-WG/CDS-M/wiki/vocab#standard)
* [contract part](https://github.com/CDSM-WG/CDS-M/wiki/vocab#contract-part)
* [metrics](https://github.com/CDSM-WG/CDS-M/wiki/vocab#metric)
* [term or condition](https://github.com/CDSM-WG/CDS-M/wiki/vocab#term-or-condition)
* [transport condition](https://github.com/CDSM-WG/CDS-M/wiki/vocab#transport-condition)
* [processing condition](https://github.com/CDSM-WG/CDS-M/wiki/vocab#processing-condition)
* [archive condition](https://github.com/CDSM-WG/CDS-M/wiki/vocab#archive-condition)

## specification
**Definition**: The specification specifies all known dimensions of data exchange. The contract parts, the technical parts, the conditions for transport, processing and archiving, but specifies also the scores on personal aspects and interoperability.   

```jsonld
{
    "context": {
        "@vocab": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#specification",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
    }
}
```

## meta data
**Definition**: contains the data related to the contract itself, like who's involved, what are their roles and when is the contract valid.  
**Attributes**:  
| name | type | cardinality | explanation | 
|---|---|---|---|
| specificationVersion | [text](http://www.w3.org/1999/02/22-rdf-syntax-ns#langString) | 1 | the version number of this instance of a specification<br>first number = use case selection<br>second = ict configuration<br>third = contract configuration |
| contractors | [contractor](https://github.com/CDSM-WG/CDS-M/wiki/vocab#contractor) | 1..n | contract parties |
| roles | enum [SUPPLIER, CONSUMER, BOTH] | 1..n | roles of the parties, corresponding to the contractor on the same index | 
| startValidity | [date](http://www.w3.org/2001/XMLSchema#date) | 0..1 | start date of the contract, only applicable at contract level |
| endValidity | [date](http://www.w3.org/2001/XMLSchema#date) | 0..1 | end date of the contract, only applicable at contract level |

```jsonld
{
  "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#meta-data",
  "@type": "metaData",
  "@context": { 
    "@vocab": "https://github.com/CDSM-WG/CDS-M/wiki/vocab/",
    "specificationVersion": { "@id": "http://purl.org/dc/terms/hasVersion" },
    "contractors": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#contractor", "@container": "@list" },
    "roles": { "@id": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#role", "@container": "@list" }, 
    "startValidity": { "@id": "http://www.w3.org/2001/XMLSchema#date" },
    "endValidity": { "@id": "http://www.w3.org/2001/XMLSchema#date" },
  }
}
``` 

## use case
**Definition**:  
**Attributes**:  

```jsonld 
{
    "@context": {
    "@vocab": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#use-case",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "id": {
    	"@id": "https://schema.org/identifier",
    	"@type": "xsd:text"
    },
    "externalReference": {
    	"@id": "https://schema.org/URL",
    	"@type": "xsd:text"
    },
    "story": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#story",
    "benefits": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#solution",
    "problemsSolved": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#solution",
    "standards": "https://raw.githubusercontent.com/CDSM-WG/CDS-M/building-blocks-proposal/standard.jsonld",
    "metrics": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#metrics",
    "termsAndConditions": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#term-or-condition",
    "agreements": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#agreements",
    "transport": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#transport-condition",
    "processing": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#processing-condition",
    "archive": "https://github.com/CDSM-WG/CDS-M/wiki/vocab#archive-condition",
  }
}
```

## standard
**Definition**:  
**Attributes**:  

## metric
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

## supporting objects

### contractor
**Definition**: The formal name of the contractor  
**Type**: [text](http://www.w3.org/1999/02/22-rdf-syntax-ns#langString)

### role
**Definition**: Role of the contractor  
**Type**: [text](http://www.w3.org/1999/02/22-rdf-syntax-ns#langString), allowed values: SUPPLIER, CONSUMER, BOTH

### story
**Definition**: The user story of this use case
**Attributes**: 
| name | type | cardinality | explanation | 
|---|---|---|---|
|asA|[text](http://www.w3.org/1999/02/22-rdf-syntax-ns#langString)|1|Stakeholder name, f.x. 'city'|
|iWouldLikeTo|[text](http://www.w3.org/1999/02/22-rdf-syntax-ns#langString)|1|measurable information|
|inOrderTo|[text](http://www.w3.org/1999/02/22-rdf-syntax-ns#langString)|1|describe the reason to request this data|

### solution
**Definition**: a description of the solution and to whom it applies 
**Attributes**: 
| name | type | cardinality | explanation | 
|---|---|---|---|
|to|[text](http://www.w3.org/1999/02/22-rdf-syntax-ns#langString)|1|The role to whom it applies|
|items|[text](http://www.w3.org/1999/02/22-rdf-syntax-ns#langString)|1..n|The description of the solution|

