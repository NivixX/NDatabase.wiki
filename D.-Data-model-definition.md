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
Key-value store and document oriented database are way less strict regarding the data structure. In short, you can store anything inside your NEntity as long are your attributes are `serializable`.

* **Primitive types** such as `int`, `short`, String, ...
* **Embedded objects**: you can store another objects or sub-objects inside your NEntity
* `List` of objects (everything will be converted into a json array)
* **More complex non serializable objects** such as `HashMap` or a `World` by using `JsonSerializer`

## What NEntity cannot contains ?

As you can only store serializable objects, you cannot store (by default) bukkit objects.
So for example you cannot store a `org.bukkit.World` object as a World is not serializable and actually contains multiple references of your server context. However it is actually possible to save a `World` object with NDatabase using custom serializer, see next section.

## Custom JSON serializer for bukkit objects

If you want to store a complex object such as a `org.bukkit.World`, you can write a custom `serializer` and `deserializer` and NDatabase will use them automatically.
> Let's see how we can store a World object in our NEntity !

**Write a serializer**
```java
public class WorldSerializer extends JsonSerializer<World> {

    @Override
    public void serialize(World bukkitWorld,
                          JsonGenerator jsonGenerator,
                          SerializerProvider serializerProvider) throws IOException {
        jsonGenerator.writeStartObject();
        jsonGenerator.writeStringField("worldName", bukkitWorld.getName());
        jsonGenerator.writeEndObject();
    }

}
```
With this custom serializer a Bukkit world will output the following json string : `{"worldName":"world"}`

**Write a deserializer**
```java
public class WorlDeserializer extends JsonDeserializer<World> {

    @Override
    public World deserialize(JsonParser parser, DeserializationContext ctxt) throws IOException {
        JsonNode node = parser.getCodec().readTree(parser);
        String worldName = node.get("worldName").asText();

        return Bukkit.getWorld(worldName);
    }
}
```
This custom deserializer read your json, extract the worldName and retrieve the bukkit world and return it

**Final step**
finally, you can add a World object in your NEntity and specify your serializer and deserializer !
```java
@JsonSerialize(using = WorldSerializer.class)
@JsonDeserialize(using = WorlDeserializer.class)
@JsonProperty("currentWorld")
private org.bukkit.World currentWorld;
```