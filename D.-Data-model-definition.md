## Define NEntity class
To create your savable NEntity, you just have to create a class which extends `NEntity<K>` where `K` is the type of the key.
You can currently use `UUID` `String` or other numbers types. I recommend to stick with UUID if you want to create a NEntity that represent player's data.
```java
@NTable(name = "player_data", schema = "", catalog = "")
public class PlayerData extends NEntity<UUID> {

    @JsonProperty("killCount")
    private int kills;

    // ... with getters / setters

    public PlayerStatsDTO() { }
}
```
**To define your table name** (or collection name), you have to add the `@NTable` annotation and specify a name.

NDatabase will use the JSON format to encode and decode your NEntity, and you can specify the key of your json field with `@JsonProperty`. I recommend you to always use the annotation because if you want to change your variable name, NDatabase will be able to decode by using the specified name inside the annotation.

If you need index, you can add `@Indexed` above your desired field, read more about indexes [here](https://github.com/NivixX/NDatabase/wiki/E.-NQuery---search-by-value's-field)

Finally, you have to create a default constructor which will be used by the framework.

## What NEntity can contains ?

## What NEntity cannot contains ?

## Data model <-> Bukkit Domain separation