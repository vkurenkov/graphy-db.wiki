Table generator:
https://www.tablesgenerator.com/markdown_tables#

- [x] **string.storage.db**  34 bytes

| padding | used  | bits_used | data     |
|---------|-------|-----------|----------|
| 7 bits  | 1 bit | 8 bits    | 256 bits |

- [x] **property_name.storage.db** 34 bytes

| padding | used  | bits_used | data     |
|---------|-------|-----------|----------|
| 7 bits  | 1 bit | 8 bits    | 256 bits |

- [x] **property.storage.db** 17 bytes

**dtype** int: 0; string: 1; bool: 2; float: 3;

| padding | dtype | used | property_name | data    | next_property | node    |
|---------|-------|--------|---------------|---------|---------------|---------|
| 5 bits  | 2 bits | 1 bit | 32 bits       | 32 bits | 32 bits       | 32 bits |

- [x] **node.storage.db** 13 bytes

| padding | used  | first_in_rel_id | firtst_out_rel_id | next_prop_id | labels  |
|---------|-------|-----------------|-------------------|--------------|---------|
| 7 bits  | 1 bit | 32 bits         | 32 bits           | 32 bits      | 32 bits |
 
- [x] **edge.storage.db** 33 bytes

| padding | used| first_node | second_node | first_prev_relation | first_next_relation | second_prev_relation | second_next_relation | next_property | label   |
|-------|---------|------------|-------------|---------------------|---------------------|----------------------|----------------------|---------------|---------|
| 7 bits | 1 bit  | 32 bits    | 32 bits     | 32 bits             | 32 bits             | 32 bits              | 32 bits              | 32 bits       | 32 bits |

- [x] **label.storage.db** 34 bytes

| padding | used  | bits_used | data     |
|---------|-------|-----------|----------|
| 7 bits  | 1 bit | 8 bits    | 256 bits |

