###Content Providers
Provider

opern all provider permission
```xml
<permission android:name=”orange.permission.READ_CONTENTPROVIDER”
  android:label=”Allow read content provider”
  android:protectionLevel=”normal” /> 
  <provider android:name=”.PrivProvider” 
  android:authorities=”com.orange.provider.NotePad” 
  android:readPermission=”orange.permission.READ_CONTENTPROVIDER” 
  android:exported=”true” > 
  </provider> 
 ```
 other application read this provider need add 
 `<uses-permission android:name=”orange.permission.READ_CONTENTPROVIDER”/>`

path permission

```xml
<provider android:name=”.PrivProvider”
android:authorities=”com.orange.provider.NotePad”
android:readPermission=”orange.permission.READ_CONTENTPROVIDER”
<path-permission android:pathPrefix=”/hello” android:readPermission=”READ_HELLO_CONTENTPROVIDER” />
android:exported=”true” > 
</provider>
```

grant  `android:grantUriPermissions=”true”` 
App1(has App3 provider permission) create a intent to App2(no permission), App2 can read App3 provider 
```java
Intent intent = new Intent(this,ReadProvider.class); 
intent.setClassName(“com.example.propermissiongrant”, “com.example.propermissiongrant.MainActivity”);
intent.setData(Uri.parse(“content://cn.wei.flowingflying.propermission.PrivProvider/world/1”)); 
intent.setFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION); //传递权限 startActivity(intent); 
```
4.path grant permission 
`<grant-uri-permission android:pathPrefix=”/hello” />`