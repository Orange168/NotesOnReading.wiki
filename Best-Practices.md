### Best Practices
#### Gradle configuration
**General structure**. Follow [Google's guide on Gradle for Android](http://http://tools.android.com/tech-docs/new-build-system/user-guide "Google's guide on Gradle for Android")
`gradle.properties`
```gradle
KEYSTORE_PASSWORD=password123
KEY_PASSWORD=password789
```
```java
signingConfigs {
    release {
        try {
            storeFile file("myapp.keystore")
            storePassword KEYSTORE_PASSWORD
            keyAlias "thekey"
            keyPassword KEY_PASSWORD
        }
        catch (ex) {
            throw new InvalidUserDataException("You should define KEYSTORE_PASSWORD and KEY_PASSWORD in gradle.properties.")
        }
    }
}
```
#### Retrolambda
```java
dependencies {
    classpath 'me.tatarka:gradle-retrolambda:2.4.+'
}
apply plugin: 'retrolambda'

android {
    compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
}

retrolambda {
    jdk System.getenv("JAVA8_HOME")
    oldJdk System.getenv("JAVA7_HOME")
    javaVersion JavaVersion.VERSION_1_7
}
```
#### Activities and Fragments
Square even has[ a library for building architectures mostly with Views](https://github.com/square/mortar " a library for building architectures mostly with Views"),
- Avoid using nested fragments extensively,because [matryoshka](http://delyan.me/android-s-matryoshka-problem/ "matryoshka") bugs can occur;
- Avoid putting too much code in activities.

#### Java packages architecture
```java
com.futurice.project
├─ network
├─ models
├─ managers
├─ utils
├─ fragments
└─ views
   ├─ adapters
   ├─ actionbar
   ├─ widgets
   └─ notifications
```
#### Resources
**Naming:**
```xml
fragment_contact_details.xml
view_primary_button.xml
activity_main.xml
```
**Organizing layout XMLs.**
- `android:id` as the first attribute always
- `android:layout_**` attribute at the top
- `style` attribute at the bottom
- Tag closer `/>` on its own line.
- Rather then hard coding `android:text`,using [Designtime attributes ](http://tools.android.com/tips/layout-designtime-attributes "Designtime attributes ")

#####Designtime attributes
![](http://tools.android.com/_/rsrc/1380837498962/tips/layout-designtime-attributes/design-attributes.png)
These are attributes which are used when the layout is rendered in the tool,but have no impact on the runtime.
**How to use it**
1. Add `xmlns:tools="http://schemas.android.com/tools"` to root layout
1. Use the `tools:` namespace rather than the `android: `namespace:
1. In general, you can set any Android framework attribute as a designtime attribute; 
###### Tools Attributes
**tools:layout**
`<fragment android:name="com.example.master.ItemListFragment" tools:layout="@android:layout/list_content" />`
**tools:listitem / listheader / listfooter**
```xml
<ListView
        android:id="@android:id/list"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:listitem="@android:layout/simple_list_item_2"
		/>
```
**tools:showIn** Can look the effect in the parent **activity_main**
```xml
<?xml version="1.0" encoding="utf-8"?>
<TextView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:text="@string/hello_world"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    tools:showIn="@layout/activity_main" />
```
**tools:menu**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:menu="menu1,menu2" />
	```