### Naming of generated classes

By default the library expects you to name your class `<your-class>Base`. The code generator will strip off the `Base` suffix to name your generated class. The rationale behind this approach is clear code while using your generated class. Though you declare your class as `UserBase` but you use it everywhere as:

```Java
User user = new User(firstName, lastName, age);
user.toJson();

User user = new User(userJson);
```

instead of declaring your class as `User` and use it as

```Java
UserExt user = new UserExt(firstName, lastName, age);
oer
User_ user = new User_(userJson);
```

This behavior could be changed adding `addSuffix` or `removeSuffix` options in your `build.gradle` file. Any one of these options could be applied. Modify your project level `build.gradle` file as:

```Gradle
apt {
    arguments {
        removeSuffix 'Base'
        or
        addSuffix 'Ext'
    }
}
```

The `addSuffix` option will add the specified suffix to generated class name. If `addSuffix` is set as `Ext` then the generated class will have name `<your-class>Ext`, for example `User` -> `UserExt`.

The `removeSuffix` option will remove the specified suffix to generated class name. If `removeSuffix` is set as `Base` `<your-class>Base` will generate class with `<your-class>`, for example `UserBase` -> `User`.

### JSON key generation
When not `key` option is specified in `@JsonField` annotation the name of the field is used as JSON key in parse definition. 

Sometime the convention used in JSON is not the same as Java variable naming convention. For example the JSON you get from server as a result of HTTP call may have keys defined with snake case (user_id, first_name etc). In such case either you define `key` option for all of your fields or name your fields as per the JSON data. The first one is cumbersome to write and the second deviates from Java standard. 

There is a easy way though i.e. using `jsonKeyCase` option to change project wide JSON key generation. Depending upon the value of this option the JSON key will be generated with specified convention. You can specify the option in your project level `build.gradle` file as follows:

```Gradle
apt {
    arguments {
        jsonKeyCase 'lower_snake'
    }
}
``` 
The assumption is that you are using standard Java variable naming conventions i.e. lower camel case.

Supported conventions are:

1. lower_snake (userName -> user_name)
2. upper_snake (userName -> USER_NAME)
3. lower_camel (userName -> userName)
4. upper_camel (userName -> UserName)
5. lower_hyphen (userName -> user-name)
