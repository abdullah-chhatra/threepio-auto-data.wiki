Annotate the class that you want to generate JSON parse definition with annotation `@AutoJson` and the fields you want to include with `@JsonField`. Recompile and you are done.

The generated class is derived from the annotated class with different name. By default the annotated class should end with suffix `Base` and the generated class will have name without the suffix `Base`. For example if the annotated class has name `UserBase` then generated class will have name `User`. For reason why such a behavior please check out here. You may not like this behavior, in that case you can control the naming of generated class using code generation options.

It used `org.json.*` classes so no external dependencies 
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

    @JsonField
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
            tags = reader.readStringArrayList("tags", false);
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
            writer.writeStringList("tags", tags, false);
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
