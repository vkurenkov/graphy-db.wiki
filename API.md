# gAPI

Most of gAPI calls include matching nodes under the hood. Thats why many functions have label and list of properties to match on.

  * ```AddProperty(label: String, properties: List<Property>, newProperty: Property)```
  * ```UpdateProperty(label: String, properties: List<Property>, updProperty: Property)```
  * ```UpdateProperty(label: String, updProperty: Property)```
  * ```DeleteProperty(label: String, properties: List<Property>, delProperty: Property)``` (or just key of the property)
  * ```DeleteProperty(label: String, delProperty: Property)``` (or just key of the property)
  All of the following can be duplicated for node\edge
***
  * ```AddNode(label: String, properties: List<Property>)```
  * ```DeleteNode(label: String, properties: List<Property>)```
  * ```DeleteNode(properties: List<Property>)```
  * ```DeleteNode(label: String)```

***
  * ```AddRelationship(label_from: String, label_to: String, properties_from: List<Property>, properties_to: List<Property>, relation_label: String, relation_properties: List<Property>)```
  * ```UpdateRelationship((label_from: String, label_to: String, properties_from: List<Property>, properties_to: List<Property>, upd_relation_properties: List<Property>))```
  * ```DeleteRelationship((label_from: String, label_to: String, properties_from: List<Property>, properties_to: List<Property>)```
  * ```DeleteRelationship((label_from: String, label_to: String, properties_from: List<Property>, properties_to: List<Property>, relation_label: String, relation_properties: List<Property>))```
  * ```DeleteRelationship((label_from: String, label_to: String, properties_from: List<Property>, properties_to: List<Property>, relation_properties: List<Property>))```
  * ```DeleteRelationship((label_from: String, label_to: String, properties_from: List<Property>, properties_to: List<Property>, relation_label: String)```

# IO / ID control API
Id is block number
  * ```CreateLabel(label: String): labelId```
  * ```CreateProperty(property: Property): propertyId```
  * ```AttachProperty(nodeId, propertyId)```
  * ```DeleteProperty(propertyId)```
  * ```GetProperties(nodeId)```
  * ```UpdateProperty(propertyId, property)```
  * ```CreateNode(propertyId, labelId): nodeId```
  * ```DeleteNode(nodeId)```