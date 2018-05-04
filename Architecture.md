## Data Engine (gAPI)
The module is responsible for high-level API that provides graph manipulation calls, few examples of them are _node addition_, _edge addition_, and _property editing_.

It operates on API provided by Logging and IO modules.

## Logging
Provide an API to keep database operation logging in order for graphy-db to satisfy eventual consistency properties.

## I/O
Low-level module that directly interacts with the filesystem, manages ID allocation, and the caching part of the database.