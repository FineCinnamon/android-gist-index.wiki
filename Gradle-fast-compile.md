# How To
## Fast compile with multidex gradle projects

1. Add `android:vmSafeMode="true"` to your debug `AndroidManifest.xml`

```xml    
<application
        android:name=".MyApp"
        android:hardwareAccelerated="true"
        android:vmSafeMode="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"/>
```