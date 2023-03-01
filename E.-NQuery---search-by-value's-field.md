## Index fields in your model

If you want to retrieve your entity other than with the KEY, you can index some fields and use these indexes to query your data

Player data class that contains a sub object `PlayerStatistics`
```java
public class PlayerData extends NEntity<UUID> {

    @JsonProperty("statistics")
    private PlayerStatistics statistics;

    @JsonProperty("discordId")
    @Indexed
    private String discordId;
//...
}
```
PlayerStatistics
```java
public class PlayerStatistics {

    @JsonProperty("kill")
    private int kill;

    @JsonProperty("death")
    private int death;

    @JsonProperty("score")
    @Indexed
    private int score;
//...
}
```

In this example, we want to index the `discordId`of the player and his playerstat's `score`, which is embedded in another object.
To do that, you just have to add a @Indexed annotation above the target field and NDatabase will index this field for you.

## Use index to query your model

Once your fields are indexed properly, you can query your model using your `Repository` reference and a `NQuery`

> Get a player by his discordId

```java
repository.findOne(NQuery.predicate("$.discordId >= 3432487284963298"));
```
