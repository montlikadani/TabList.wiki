You can manually add the jar file to your build path or you can use jitpack if you use maven or gradle:
## Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.montlikadani</groupId>
        <artifactId>TabList</artifactId>
        <version>LATEST</version> <!-- Change the LATEST to the current version of plugin -->
        <scope>provided</scope>
    </dependency>
</dependencies>
```
## Gradle
```gradle
repositories {
    maven { 
        url 'https://jitpack.io' 
    }
}
dependencies {
    implementation 'com.github.montlikadani:TabList:LATEST' //Change the LATEST to the current version of plugin
}
```

For API methods: [TabListAPI](https://github.com/montlikadani/TabList/blob/master/bukkit/src/main/java/hu/montlikadani/tablist/bukkit/API/TabListAPI.java)