Constraints are available via OCL statements on relationships. Therefore, when constructing such statements, following OCL syntax is required. 

## Relationships
The list of available functions and attributes of relationships is listed below:
        
* getSourceNode(): returns the instance of the source end of the relationship.
* getTargetNode(): returns the instance of the target end of the relationship.
* getLinktype(): the type of the relationship, for example “Generalization”.
* getName(language): the name of the relationship in a given language.
* getSourceCardinality(): the cardinality at the tail end of the relationship.
* getTargetCardinality(): the cardinality at the head end of the relationship.

## Instances
Of course, you can access instances from relationships. Instances have these available attributes:

* getName(language): the name of the instance in a given language.
* getRDF(): the RDF source of the instance.
* getStereotype(): the type of the instance, for example “Kind” or “Relator”.
* getAttributes(): a list of attributes in a given language, where attribute.getName() returns the name of the attribute and attribute.getType() returns the type of the attribute. For example, if an instance has the following attributes:


            {'{cs: [atrObjCS1,atrObjCS2], en: [atrObjEN1,atrObjEN2]}'}
            
invoking the aforementioned functions returns

            atrObjCS1.getName() = “Jméno” <br/>
            atrObjCS1.getType() = “String”<br/>
            atrObjCS2.getName() = “Věk”<br/>
            atrObjCS2.getType() = “Integer”<br/>
            atrObjEN1.getName() = “Name”<br/>
            atrObjEN1.getType() = ”String”<br/>
            atrObjEN2.getName() = “Age”<br/>
            atrObjEN2.getType() = “Integer”

