If you are using ProGuard then make sure you add below lines to your proguard-rules.pro file.

```ProGuard
-keep class * implements android.os.Parcelable {
   public static final android.os.Parcelable$Creator *;
}

-keep class * implements com.abdullah.threepio.autodata.json.JsonParsable {
   public static final com.abdullah.threepio.autodata.json.JsonParsable$JsonCreator *;
}
```