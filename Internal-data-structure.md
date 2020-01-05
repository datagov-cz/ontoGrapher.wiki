Currently, the component stores the following information about the project that cannot be inferred:

## Packages
Packages are represented as a JSON Object, where the key is the name of the package and the value is an array containing instances.

## Diagrams
Diagrams are represented as a JSON Object, where the key is the name of the diagram and the value is a JSON object containing the diagram. This is the same object that is serialized when you attempt to save the project. This object contains the elements' positions and visual connections between them.

## Instances
Instances contain the following information:

| Name        | Accepts | Description                                                                                       |
|-------------|---------|---------------------------------------------------------------------------------------------------|
| id          | string  | Component-created unique class instance ID.                                                       |
| names       | object  | JSON object; the key:value corresponds to language code:instance name under that language.        |
| connections | object  | JSON object; the key:value corresponds to relationship instance ID:class instance ID.             |
| name        | string  | Name of the class; this is commonly pulled from a remote source as rdfs:label.                    |
| iri         | string  | IRI of the class.                                                                                 |
| description | string  | Optional; provides a description. This is commonly pulled from a remote source as dc:description. |
| source      | string  | Name of the source ontology, for example "Zs-GOV".                                                |
| attributes  | object  | JSON object; the key:value corresponds to language code:array of attributes. For more information, see Attributes                                                                                    |
| notes       | object  | JSON object; the key:value corresponds to language code:instance notes under that language.       |
| hidden| boolean| Whether the element is hidden on the canvas.       |

## Relationships
Relationships contain the following information:

| Name              | Accepts | Description                                                                                       |
|-------------------|---------|---------------------------------------------------------------------------------------------------|
| id                | string  | Component-created unique relationship ID.                                                         |
| names             | object  | JSON object; the key:value corresponds to language code:relationship name under that language.    |
| sourceID          | string  | ID of the instance from which the relationship points.                                            |
| targetID          | string  | ID of the instance to which the relationship points.                                              |
| sourceCardinality | string  | Cardinality on the side of the instance from which the relationship points.                       |
| targetCardinality | string  | Cardinality on the side of the instance to which the relationship points.                         |
| name              | string  | Name of the relationship; this is commonly pulled from a remote source as rdfs:label.             |
| iri               | string  | IRI of the relationship.                                                                          |
| description       | string  | Optional; provides a description. This is commonly pulled from a remote source as dc:description. |
| source            | string  | Name of the source ontology, for example "Zs-GOV".                                                |
| constraints       | array   | see Constraints                                                                                   |
| notes             | object  | JSON object; the key:value corresponds to language code:instance notes under that language.       |
| hidden| boolean| Whether the element is hidden on the canvas.       |

## Attributes

Attributes can be described as follows:

| Name  | Accepts | Description                                               |
|-------|---------|-----------------------------------------------------------|
| value| string  | Value of the attribute.                                    |
| name  | string  | Name of the attribute.                                    |
| iri   | object  | IRI of the attribute.                                     |
| type  | string  | IRI of the type of the attribute; for example xsd:string. |
| array | boolean | Whether this type represents an array or not.             |

## Constraints

Constraints can be described as follows:

| Name  | Accepts | Description                                               |
|-------|---------|-----------------------------------------------------------|
| value| string  | Value of the attribute.                                    |
| name  | string  | Name of the attribute.                                    |
| iri   | object  | IRI of the attribute.                                     |
| type  | string  | IRI of the type of the attribute; for example xsd:string. |
| array | boolean | Whether this type represents an array or not.             |