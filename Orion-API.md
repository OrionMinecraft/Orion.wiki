Repository contains sources & javadoc jar as well

## Repository
Gradle:
```groovy
repositories {
    maven {
        name = 'mikroskeem-repo'
        url = 'https://repo.wut.ee/repository/mikroskeem-repo'
    }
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
```groovy
dependencies {
    compileOnly group: 'com.destroystokyo.paper', name: 'paper', version: '1.12-R0.1-SNAPSHOT'
    compileOnly group: 'eu.mikroskeem', name: 'orion.api', version: '0.0.1'
}
```

Maven:
```xml
<dependencies>
    <!-- Note: `./paper j` and `mvn install` in Paper-Server directory -->
    <dependency>
        <groupId>com.destroystokyo.paper</groupId>
        <artifactId>paper</artifactId>
        <version>1.12.2-R0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>

    <!-- Orion API -->
    <dependency>
        <groupId>eu.mikroskeem</groupId>
        <artifactId>orion.api</artifactId>
        <version>0.0.2-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```