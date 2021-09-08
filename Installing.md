
### Android Studio

1) add the Ubudu nexus repository url to your build.gradle file:

```
    repositories {
        mavenCentral()
        maven { url 'https://nexus.ubudu.com/repository/maven-releases/' }
        maven { url "https://jitpack.io" }
    }
```

2) then add the following dependency:

```
    dependencies {
        compile('com.ubudu.indoorlocation:ubudu-indoor-location-sdk:3.0.9@aar') {
            transitive = true
        }
        // …
    }
```