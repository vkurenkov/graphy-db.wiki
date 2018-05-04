Table generator:
https://www.tablesgenerator.com/markdown_tables#

**string.storage.db**

| used  | bits_used | data     | padding |
|-------|-----------|----------|---------|
| 1 bit | 9 bits    | 512 bits | 6 bits  |

**property_name.storage.db**

| used  | bits_used | data     | padding |
|-------|-----------|----------|---------|
| 1 bit | 9 bits    | 512 bits | 6 bits  |

**property.storage.db**

| used  | dtype  | padding | name_ref | data    | next_property |
|-------|--------|---------|----------|---------|---------------|
| 1 bit | 3 bits | 4 bits  | 32 bits  | 32 bits | 32 bits       |

**node.storage.db**

| used  | padding | next_rel_id | next_prop_id | labels  | data    |
|-------|---------|-------------|--------------|---------|---------|
| 1 bit | 7 bits  | 32 bits     | 32 bits      | 32 bits | 32 bits |

**edge.storage.db**

| used  | first_in_chain? | padding | first_node | second_node | first_prev_relation | first_next_relation | second_prev_relation | second_next_relation | next_property |
|-------|----------------|---------|------------|-------------|---------------------|---------------------|----------------------|----------------------|---------------|
| 1 bit | 1 bit          | 6 bits  | 32 bits    | 32 bits     | 32 bits             | 32 bits             | 32 bits              | 32 bits              | 32 bits       |

**label.storage.db**

| used  | bits_used | data     | padding |
|-------|-----------|----------|---------|
| 1 bit | 9 bits    | 512 bits | 6 bits  |