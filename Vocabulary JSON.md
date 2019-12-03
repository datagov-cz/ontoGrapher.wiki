As described in [Local Files](Local%20files.md), the component is able to load vocabularies based on JSON filed located by an URL. This article describes the format that you need to follow for this JSON file.

The object consists of individual vocabularies, which are represented by key : value, where the key is the name of the vocabulary and the value is another object with data describing the vocabulary. For example:

```
{
	"vocabulary1": ...,
	"vocabulary2": ...,
	...
}
```

The value has the following entries:

* type: is either "stereotype" or "model". This determines whether the elements contained in the vocabulary are imported as stereotypes (classes and relationships), or as a model (classes).
* endpoint: describes the SPARQL endpoint. This is used for querying the store for elements.
* language: Language code. Is used in the query as `lang(language)`.
* sourceIRI: IRI of the vocabulary.
* propertyIRI: IRI of the property that determines whether the resource belongs to the vocabulary. Is used in the query as `?resource <propertyIRI> <sourceIRI>`.
* labelIRI: IRI of the property that describes the label of the resource.
* definitionIRI: IRI of the property that describes the definition of the resource.
* classIRI: Array of IRIs of the class types.
* relationshipIRI: Array of IRIs of the relationship types.
* attributes: Describes attributes.

#### Attributes

The entry attributes describes attributes that are generated for all instances of classes on creation. The format of this entry is an array of objects:

* name: The name of the attribute.
* iri: IRI of the attribute.
* type: Type of the attribute. If enclosed in an array, it is understood that the type is an array of the described types.

#### Example
 
Consider the following JSON:

```
{
	"ZS-GOV": {
		"type": "stereotype",
		"endpoint": "https://slovník.gov.cz/sparql",
		"language": "cs",
		"propertyIRI": "http://www.w3.org/2004/02/skos/core#inScheme",
		"sourceIRI": "https://slovník.gov.cz/základní/glosář",
		"labelIRI": "http://www.w3.org/2004/02/skos/core#prefLabel",
		"definitionIRI": "http://www.w3.org/2004/02/skos/core#definition",
		"classIRI": ["http://www.w3.org/2002/07/owl#Class"],
		"relationshipIRI": ["http://www.w3.org/2002/07/owl#ObjectProperty"],
		"attributes": [
		  {
			"name": "term label",
			"iri": "rdfs:label",
			"type": "xsd:string"
		  },
		  {
			"name": "search index",
			"iri": "skos:altLabel",
			"type": ["xsd:string"]
		  }
		]
	  }
}
```

This JSON loads a single vocabulary, ZS-GOV, as stereotypes. The component finds them as any resources that are of type `http://www.w3.org/2002/07/owl#Class` (in case of classes) or `` (in case of relationships) and are `http://www.w3.org/2004/02/skos/core#inScheme` of `https://slovník.gov.cz/základní/glosář`. Their name is taken from the property `http://www.w3.org/2004/02/skos/core#prefLabel@language` and their description from `http://www.w3.org/2004/02/skos/core#definition@language`. Finally, attributes are added.

