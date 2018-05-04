Table generator:
https://www.tablesgenerator.com/markdown_tables#

**String.db block**

| used  | bits_used | data     | padding |
|-------|-----------|----------|---------|
| 1 bit | 9 bits    | 512 bits | 6 bits  |

**Property_name.db block**

| used  | bits_used | data     | padding |
|-------|-----------|----------|---------|
| 1 bit | 9 bits    | 512 bits | 6 bits  |

**Property.db block**

| used  | dtype  | padding | name_ref | data    | next_property |
|-------|--------|---------|----------|---------|---------------|
| 1 bit | 3 bits | 4 bits  | 32 bits  | 32 bits | 32 bits       |

**Node.db block**

| used  | padding | next_rel_id | next_prop_id | labels  | data    |
|-------|---------|-------------|--------------|---------|---------|
| 1 bit | 7 bits  | 32 bits     | 32 bits      | 32 bits | 32 bits |

**Edges.db block**

**Label.db block**
