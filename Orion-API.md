Repository contains sources & javadoc jar as well

## Repository
Gradle:
```kotlin
repositories {
    maven("https://repo.wut.ee/repository/mikroskeem-repo")
}
```

Maven:
```xml
<repositories>
    <repository>
        <id>mikroskeem-repo</id>
        <url>https://repo.wut.ee/repository/mikroskeem-repo/</url>
    </repository>
</repositories>
```

## Dependency
Gradle:
```kts
dependencies {
    compileOnly("com.destroystokyo.paper:paper:1.13.2-R0.1-SNAPSHOT")
    compileOnly("eu.mikroskeem:orion.api:0.0.4-SNAPSHOT")
}
```

Maven:
```xml
<dependencies>
    <!-- Note: `./paper j` and `mvn install` in Paper-Server directory -->
    <dependency>
        <groupId>com.destroystokyo.paper</groupId>
        <artifactId>paper</artifactId>
        <version>1.13.2-R0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>

    <!-- Orion API -->
    <dependency>
        <groupId>eu.mikroskeem</groupId>
        <artifactId>orion.api</artifactId>
        <version>0.0.4-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```