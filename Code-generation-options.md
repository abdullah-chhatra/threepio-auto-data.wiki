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
