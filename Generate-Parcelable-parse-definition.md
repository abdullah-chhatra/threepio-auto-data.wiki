Annotate the class that you want to generate `Parcelable` parse definition with annotation `AutoParcel` and recompile the application. That's basically it!

No wait, there is a bit more. The generated class is derived from the annotated class with different name. By default the annotated class should end with suffix `Base` and the generated class will have name without the suffix `Base`. For example if the annotated class has name `UserBase` then generated class will have name `User`. For reason why such a behavior please check out here. You may not like this behavior, in that case you can control the naming of generated class using [code generation options](https://github.com/abdullah-chhatra/threepio-auto-data/wiki/Code-generation-options).

Let's see an example:

```Java
@AutoParcel
public class UserBase {

    String firstName;
    String lastName;
    int age;
    List<String> tags;

    @ParcelIgnore
    int status;

    // Required no argument constructor.
    public UserBase() {
    }
    
    public UserBase(String firstName, String lastName, int age) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.age = age;
    }

    // Other methods...
}
```

After compiling the project below class will be generated:

```Java
public class User extends UserBase implements Parcelable
{
    public User() {
        super();
    }

    public User(String firstName, String lastName, int age) {
        super(firstName, lastName, age);
    }

    protected User(Parcel in) {
        firstName = in.readString();
        lastName = in.readString();
        age = in.readInt();
        tags = in.createStringArrayList();
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeString(firstName);
        dest.writeString(lastName);
        dest.writeInt(age);
        dest.writeStringList(tags);
    }

    @Override
    public int describeContents() {
        return  0;
    }

    public final static Creator<User> CREATOR = new Creator<User>() {
        
        @Override
        public User createFromParcel(Parcel in) {
            return new User(in);
        }

        @Override
        public User[] newArray(int size) {
            return new User[size] ;
        }
    };
}
```

Use the generated class where ever you intend to use your class. 

```Java
User user = new User(firstName, lastName, age);
user.addTag("tag1");

Intent intent = new Intent(this, SomeActivity.class);
intent.putExtra("user", user);
```

```Java
User user = getIntent().getParcelableExtra("user");
```

### Fields included
All the instance members with public, protected or default modifiers that are not declared transient are included in parse definition.

Notice in the example the field `status` is annotated with `@ParcelIgnore` annotation. This annotation marks a field to be ignored that otherwise could have been included in code generation.

#### Supported types
Following types are supported as of now:
 1. Primitive types and their arrays.
     1. Boolean
     2. Byte
     3. Integer
     4. Long
     5. Float
     6. Double
 2. String, String array and String list.
 3. Instance, array and list of classes implementing `Parcelable`.
 4. `Bundle`

#### Constructors
All the constructors of base class will have a forwarding counterpart in the generated class. This will allow the ease of creation as intended. You can see from the example given: constructor `UserBase(String, String, int)` has a forwarding counterpart in generated class as `User((String, String, int)`.

The annotated class must have a no argument constructor in order to work with this library.
 
### Custom processing
You can listen to parse events i.e. end of encode or decode by implementing `ParcelListener`  interface in your class. Here you have a chance to do some post processing or handle encode and decode of fields with complex datatype.

```Java
@AutoParcel
public class UserBase implements ParcelListener {
    
    @Override
    public void onReadParcel(Parcel in) {
         //Custom processing
    }

    @Override
    public void onWriteParcel(Parcel out, int flags) {
         //Custom processing
    }
}
```

#### AutoJson with AutoParcel

It is possible to apply `@AutoJson` and `@AutoParcel` annotation to a class. This will generate both Parcelable and JSON parse definition in single derived class.