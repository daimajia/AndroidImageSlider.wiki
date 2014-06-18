Let's getting start to use `AndroidImageSlider`.

The first thing you have to do, is to load this library to your environment.

### Adding The Library

#### Step 1

If you are using Android Studio, just add a one line code to your project root `build.gralde`.

```groovy
dependencies {
    compile 'com.daimajia.slider:library:1.0.5@aar'
}
```

Then click the `sync now` button in the Android Studio toolbar to make sure that the library will be downloaded to the local storage.

If you are using maven to manage your project, add the following to your `pom.xml`:

```xml
<dependency>
    <groupId>com.daimajia.slider</groupId>
    <artifactId>library</artifactId>
    <version>1.0.5</version>
    <type>apklib</type>
</dependency>
```

#### Step 2

Add permissions (if necessary) to your `AndroidManifest.xml`

```xml
<!-- if you want to load images from the internet -->
<uses-permission android:name="android.permission.INTERNET" /> 

<!-- if you want to load images from a file OR from the internet -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

**Note:** If you want to load images from the internet, you need both the `INTERNET` and `READ_EXTERNAL_STORAGE` permissions to allow files from the internet to be cached into local storage.

If you want to load images from drawable, then no additional permissions are necessary.


That's it for configuration, Let's [start to using](Start-Using) this. 
