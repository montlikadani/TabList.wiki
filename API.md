## Some of API documentation for developers
The current API implementation in this plugin is not well-documented, but it is not very difficult to understand which methods do what. Also, there is no any event fired, but will get added if there are any user-request.

More API methods can be found in [TabListAPI](https://github.com/montlikadani/TabList/blob/master/bukkit/src/main/java/hu/montlikadani/tablist/bukkit/API/TabListAPI.java) class.

# Creating a fake player
_This method only adds a new player to the player list not spawns a new entityplayer, or adds into player count list (server list)._

```java
/**
 * Create and returns a new fake player with their settings.
 * 
 * @param owner {@link Player}
 * @param name The fake player name
 * @param realUUID An uuid which should be a real & registered player uuid, that refers to player skin. (The server should be online mode)
 * @param pingLatency The fake player current ping latency (> -1)
 * @return {@link IFakePlayers} the new fake player
 */
public IFakePlayers createNewFakePlayer(Player owner, String name, String realUUID, int pingLatency) {
    IFakePlayers fp = new FakePlayers();
    fp.setName(name);
    fp.createNewFakePlayer(owner, realUUID, pingLatency);
    return fp;
}
```
# Sending tab header/footer
This implementation works on 1.8+ and higher versions as it described on the main site of the plugin.

```java
TabTitle.sendTabTitle(player, "Header", "Footer");
```
# Implementing into project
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