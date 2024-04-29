The objective of the _Conceptual Data Model_ is to visualize and understand the entities association before building the data base.
It is a data representation, easy to understand and easy to describe the entity system information. NO CODE - NATURAL LANGUAGE - FUTUR CODE

* Entity: object modelisation
* Association: modeling an association between two or more entities
* Cardinality: modeling of minimum and maximum participations of an entity in a relationship
* Properties: modeling descriptive information attached to an entity
* Identifier: modeling of the properties contributing to the unique determination of an occurrence of an entity.

However, a MCD cannot be insert in a data base without some modification. It is indeed necessary to transform the MCD to MLD (_Logic Data Model_). 

This transformation means:
1. the "entities" become "tables". 
2. the "ID" becomes a "primary key". It helps to identify in unique way a table registration. In consequence, the keys value are necessary and not null.
3. my "properties" become "attributs" of the relation.
4. there are "stangers keys" which are initially an ID of my MCD and help to connect the tables and garanty the data consistency.
