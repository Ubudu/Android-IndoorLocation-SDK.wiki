
### Android Studio

1) add the Ubudu nexus repository url to your build.gradle file:

```
    repositories {
        mavenCentral()
        maven { url 'http://nexus.ubudu.com:8081/repository/maven-releases/' }
        maven { url "https://jitpack.io" }
    }
```

2) then add the following dependency:

```
    dependencies {
        compile('com.ubudu.indoorlocation:ubudu-indoor-location-sdk:3.0.8@aar') {
            transitive = true
        }
        // …
    }
```