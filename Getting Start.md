Let's getting start to use AndroidImageSlider.
The first thing you have to do, is to load this library to your environment.

###Adding the library.


####Step1

If you are using Android Studio, just add a one line code to your project root `build.gralde`.

```groovy
dependencies{
    compile 'com.daimajia.slider:library:1.0.1@aar'
}
```

If you are using maven to manage your project, add below to your `pom.xml`

```xml
<dependency>
    <groupId>com.daimajia.slider</groupId>
    <artifactId>library</artifactId>
    <version>1.0.1</version>
    <type>apklib</type>
</dependency>
```

then, please click the `sync now`, on the top of the Android Stuio to make sure that the library will be downloaded to the local storage.

####Step2


add `storage` and `internet` permissions to your `AndroidManifest.xml`.

```xml
<uses-permission android:name="android.permission.INTERNET" /> 
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

That's it for configuration, Let's [start to using](Wiki/Start-Using) this. 

