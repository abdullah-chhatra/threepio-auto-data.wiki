Annotate the class that you want to generate JSON parse definition with annotation `@AutoJson` and the fields you want to include with `@JsonField`. Recompile and you are done.

The generated class is derived from the annotated class with different name. By default the annotated class should end with suffix `Base` and the generated class will have name without the suffix `Base`. For example if the annotated class has name `UserBase` then generated class will have name `User`. For reason why such a behavior please check out here. You may not like this behavior, in that case you can control the naming of generated class using [code generation options](https://github.com/abdullah-chhatra/threepio-auto-data/wiki/Code-generation-options).

It uses `org.json.*` classes so no external dependencies 
Let's see an example:

```Java
@AutoJson
public class UserBase {

    @JsonField
    String firstName;

    @JsonField(optional = true, defaultValue = "")
    String lastName;

    @JsonField(key = "user_age")
    int age;

    @JsonField(optional = true)
    List<String> tags;

    public UserBase() {

    }

    public UserBase(String firstName, int age) {
    }
}
```

After you recompile your project a class will be generated that will look like:

``` Java
public class User extends UserBase implements JsonParsable {

    public User() {
        super();
    }

    public User(String firstName, int age) {
        super(firstName, age);
    }

    public User(JSONObject in) throws JSONException {
        try {
            JsonReader reader = new JsonReader(in);
            firstName = in.getString("firstName");
            lastName = in.optString("lastName", "");
            age = in.getInt("user_age");
            tags = reader.readStringArrayList("tags", true);
        } catch (JSONException e) {
            throw new JSONException(("User -> "+ e.getMessage()));
        }
    }

    @Override
    public JSONObject toJson() throws JSONException {
        try {
            JSONObject out = new JSONObject();
            JsonWriter writer = new JsonWriter(out);
            out.put("firstName", firstName);
            out.put("lastName", lastName);
            out.put("user_age", age);
            writer.writeStringList("tags", tags, true);
            return out;
        } catch (JSONException e) {
            throw new JSONException(("User -> "+ e.getMessage()));
        }
    }

    public final static JsonCreator<User> JSON_CREATOR = new JsonCreator<User>() {

        @Override
        public User create(JSONObject in) throws JSONException {
            return new User(in);
        }

        @Override
        public User[] createArray(int size) {
            return new User[size] ;
        }
    };
}
```

Use the generated class in your code.

```Java
User user = new User(jsonObject);
...
JSONObject userJson = user.toJson();
```

The annotated class must have a no argument constructor in order to work with this library.

###Restriction on class fields
Fields with `private`, `static`, `final` and/or `transient` modifiers are not allowed.

###Supported datatypes

Following types are supported as of now:

1. Primitive types and their arrays.
    1. Boolean
    2. Integer
    3. Long
    4. Double
2. String, String array and String list.
3. Instance, array and list of classes implementing `JsonParsable` interface.

### Constructors
All the constructors of base class will have a forwarding counterpart in the generated class. This will allow the ease of creation as intended. You can see from the example given: constructor `UserBase(String, int)` has a forwarding counterpart in generated class as `User(String, int)`.

### JSON field options
#### JSON key
By default the name of field is used as key for generating parse definition, however you could override this with `key` option of `@JsonField` annotation as in case of `age` member in our example. 

```Java
@JsonField(key = "user_age")
int age;
```

It is also possible to change project wide key generation for parse definition. Please check [code generation options](https://github.com/abdullah-chhatra/threepio-auto-data/wiki/Code-generation-options#json-key-generation).

#### Optional fields
By default all the fields are required, however it is possible to specify a field optional using `optional` option of `@JsonField`.

```Java
@JsonField(optional = true, defaultValue = "")
String lastName;

@JsonField(optional = true)
List<String> tags;
```

In case fields of supported primitive and String types a `defaultValue` could also be specified that will be assigned to the field if corresponding key is not present in JSON. Specifying `defaultValue` for other types has no effect. In such case `null` value will be assigned to the field if corresponding key is not present in JSON.

If key corresponding to required filed is not present in JSON a `JSONException` will be thrown at run time. 

### Custom processing
You can listen to parse events i.e. end of encode or decode by implementing `JsonParseListener`  interface in your class. Here you have a chance to do some post processing or handle encode and decode of fields with complex datatype.

```Java
@AutoJson
public class UserBase implements JsonParseListener {
    @Override
    public void onReadJson(JSONObject in) throws JSONException {
        //Custom processing
    }

    @Override
    public void onWriteJson(JSONObject out) throws JSONException {
        //Custom processing
    }
}
```

#### AutoJson with AutoParcel

It is possible to apply `@AutoJson` and `@AutoParcel` annotation to a class. This will generate both Parcelable and JSON parse definition in single derived class.