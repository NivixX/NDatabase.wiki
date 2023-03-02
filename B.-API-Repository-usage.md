## Get a repository for your datamodel

```java
Repository<UUID, YourData> repository = NDatabase.api().getOrCreateRepository(YourData.class);
```

## All methods exposed in repository

| repository.\<method-name>      | Sync | Async | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|--------------------------------|------|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| get(*key*)                     | ✔️   | ✔️    | Return an entity by key, return null if doesn't exist                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| insert(*nEntity*)              | ✔️   | ✔️    | Insert an entity, will throw an `DuplicateKeyException` if a value with this key already exist.                                                                                                                                                                                                                                                                                                                                                                                                   |
| upsert(*nEntity*)              | ✔️   | ✔️    | Insert or update an entity if already exist, most of database support upsert operation without extra performances cost, so you can use it over `insert` if you don't want to worry about if the value is already present or not.                                                                                                                                                                                                                                                                  |
| update(*nEntity*)              | ✔️   | ✔️    | Update an existing entity, will throw an `NEntityNotFoundException` if a value with this key doesn't exist                                                                                                                                                                                                                                                                                                                                                                                        |
| delete(*nEntity*)              | ✔️   | ✔️    | Delete an existing entity, will throw an `NEntityNotFoundException` if an entity with this key doesn't exist                                                                                                                                                                                                                                                                                                                                                                                      |
| delete(*key*)                  | ✔️   | ✔️    | Same as previous but only with key argument     
| findOne(NQuery)                  | ✔️   | ✔️    | Find one entity given value's property, more infos in [NQuery page](https://github.com/NivixX/NDatabase/wiki/E.-NQuery---search-by-value's-field)            
| find(NQuery)                  | ✔️   | ✔️    | Find multiple entities given value's property, more infos in [NQuery page](https://github.com/NivixX/NDatabase/wiki/E.-NQuery---search-by-value's-field)                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| streamAllValues(*key*)         | ✔️   | ✔️    | Fetch all your entities into a `Stream`, note that it will not overflow your memory as the stream internally work with a cursor, more info about how a cursor work [here](https://docs.oracle.com/javase/tutorial/jdbc/basics/retrieving.html)                                                                                                                                                                                                                                                    |
| streamAndFind(*predicate*)              | ❌    | ✔️    | Find a list of entities given a predicate (for example `playerDTO -> playerDTO.getScore() > 20`). /!\ be aware that by design, the Key-value store value's fields are not indexed, this method will stream your entities, convert it into objects and apply your predicate, so you don't wanna overuse it especially for large databases. |
| streamAndFindOne(*predicate*)           | ❌    | ✔️    | Same as above but only return one result that match your predicate                                                                                                                                                                                                                                                                                                                                                                                                                                |
| computeTop(topK, *comparator*) | ❌    | ✔️    | Stream all your entities and compute a top, useful for doing ranking (for example `.computeTopAsync(10, (o1, o2) -> o2.getScore() - o1.getScore())` to return top10 by score)                                                                                                                                                                                                                                                                                                                     |
| deleteAll()                    | ✔️   | ✔️    | Truncate your collection                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

## Exception handling
All throwed exception will be wrapped as `NDatabaseException`and are runtime exceptions. You can catch more specific exception if it's required (see here). The way exceptions are handled will be different between sync and async.

If you want to handle an exception **__asynchronously__**, you have two ways to consume the exception if the async task ended exceptionally
```java
repository.getAsync(player.getUUID())
        .thenSync((playerDTO, throwable) -> {
            if(throwable != null) {
                // an exception occurred in the async thread
                // handle your exception here
                player.kickPlayer("an error occurred while loading your profile, please try again later.");
                return;
            }
            loadPlayerInventory(player, playerDTO);
        });
```
If handling the exception is not critical or required, you can choose to ignore it by using the monoConsumer lambda version. NDatabase will catch the exception in the async thread for you and print the error message. Note that your callback won't be called if there is an exception.
```java
repository.getAsync(player.getUUID())
        .thenSync((playerDTO) -> {
            // If there is an exception, this callback will not be called
            loadPlayerInventory(player, playerDTO);
        });
```
