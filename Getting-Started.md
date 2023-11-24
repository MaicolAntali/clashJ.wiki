# Getting Started

To start using ClashJ, you'll need Java 17 or higher. Follow these simple steps:

_Note: You have to replace `LAST_VERSION` with the current last version._

## Gradle

1. Add JitPack repository to your `build.gradle`:
   ```gradle
   repositories {
      // ...
      maven { url 'https://jitpack.io' }
   }
   ```

2. Add ClashJ as a dependency:
   ```gradle
   dependencies {
      implementation 'com.github.MaicolAntali:clashJ:LAST_VERSION'
   }
   ```

## Maven 

1. Add JitPack repository to your `pom.xml`:
   ```xml
    <repositories>
      <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
      </repository>
    </repositories>
   ```

2. Add ClashJ as a dependency:
   ```xml
     <dependency>
       <groupId>com.github.MaicolAntali</groupId>
       <artifactId>clashJ</artifactId>
       <version>LAST_VERSION</version>
     </dependency>
   ```

## Usage Example

### Simple Usage Example
This simple usage example demonstrates how to use ClashJ to retrieve player and clan information. It builds a client with your email and password, fetches player and clan data, and prints relevant details:

```kotlin
fun main() = runBlocking {
    // Build a client with the default options
    val client = Client("email", "password")

    // Login into the Clash of Clans developer website
    client.login()

    // Retrieve player info
    val player = client.getPlayer("#tag").await()
    println("Name: ${player.name}, TH lvl: ${player.townHallLevel}")

    // Retrieve clan info
    val clan = client.getClan("#tag").await()
    println("Name: ${clan.name}, Tag: ${clan.tag}")
}
```

### Event Usage Example
This event usage example showcases how to set up event monitoring with ClashJ. It registers callbacks for the "JoinClan" event (player joining a clan) and the "MemberJoin" event (new member joining a clan). When these events occur, the registered callbacks print messages to indicate the events' significance.

```kotlin
fun main() = runBlocking {
    val eventClient = EventClient("email", "password")

    // Add player and clan to monitored events
    eventClient.addPlayerToMonitoredEvent("#playerTag")
    eventClient.addClanToMonitoredEvent("#clanTag")

    // Register a callback for the "JoinClan" event
    eventClient.registerPlayerCallback(MonitoredEvent.PlayerEvents.JoinClan) { _, current ->
        println("${current.name} has joined a clan.")
    }

    // Register a callback for the "MemberJoin" event
    eventClient.registerClanCallback(MonitoredEvent.ClanEvents.MemberJoin) { _, current, member ->
        println("${member.name} has joined the clan ${current.name}.")
    }

    // Login and start polling for events
    eventClient.login()
    eventClient.startPolling()
}
```
