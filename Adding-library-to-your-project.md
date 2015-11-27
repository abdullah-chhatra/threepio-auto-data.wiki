Modify your project level `build.gradle` file as follows:

```Gradle
buildscript {
    dependencies {
        // Other dependencies...
        classpath 'com.neenbedankt.gradle.plugins:android-apt:1.8'
    }
}

allprojects {
    repositories {
        jcenter()
        maven {
            url  "http://dl.bintray.com/achhatra/maven"
        }
    }
}
```

Apply below plugin to your module level `build.gradle` file:

```Gradel
apply plugin: 'com.neenbedankt.android-apt'
```

in `dependencies` add following lines:

```Gradel
dependencies {
    // Other dependencies...
    compile 'com.abdullah.threepio:auto-parcel:1.0.0'
    apt 'com.abdullah.threepio:code-generator:1.0.0'
}
```
