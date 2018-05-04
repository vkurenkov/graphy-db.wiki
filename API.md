# gAPI

Most of gAPI calls include matching nodes under the hood. Thats why many functions have label and list of properties to match on.

  * ```AddProperty(label: String, properties: List<Property>, newProperty: Property)```
  * ```UpdateProperty(label: String, properties: List<Property>, updProperty: Property)```
  * ```UpdateProperty(label: String, properties: List<Property>, updProperty: Property)```

  * ```DeleteProperty(label: String, properties: List<Property>, delProperty: Property)``` (or just key of the property)
  * ```DeleteProperty(label: String, delProperty: Property)``` (or just key of the property)
  All of the following can be duplicated for node\edge
***
  * ```AddNode(label: String, properties: List<Property>)```
  * ```DeleteNode(label: String, properties: List<Property>)````
  * ```DeleteNode(properties: List<Property>)````
  * ```DeleteNode(label: String)````

***
  * ```AddRelationship```
  * ```UpdateRelationship```
  * ```DeleteRelationship```

# Database Engine
# IO / ID control