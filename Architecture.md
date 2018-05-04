<img src="https://user-images.githubusercontent.com/4092658/39643922-f31b30a8-4fde-11e8-8866-a30b389322e4.png" width=70% height=70%>

## Data Engine (gAPI)
The module is responsible for high-level API that provides graph manipulation calls, few examples of them are _node addition_, _edge addition_, and _property editing_.

It operates on API provided by Logging and IO modules.

## EventualConsister
Provides an API to keep database operation logging in order for graphy-db to satisfy eventual consistency properties.

## I/O
Low-level module that directly interacts with the filesystem, manages ID allocation, and the caching part of the database.