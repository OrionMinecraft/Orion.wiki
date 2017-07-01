# API

# Obsolete section. It's here for historical purposes right now.

**Orion API is not stable yet. Expect massive changes and many headaches.**

Repository contains sources & javadoc jar as well

## Repository
Gradle:
```groovy
repositories {
    maven {
        url "http://dl.bintray.com/mikroskeem/mikroskeem-repo"
    }
}
```

Maven:
```xml
<repositories>
    <repository>
        <id>bintray-mikroskeem-mikroskeem-repo</id>
        <name>bintray</name>
        <url>http://dl.bintray.com/mikroskeem/mikroskeem-repo</url>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>
</repositories>
```

## Dependency
Gradle:
```groovy
compile 'eu.mikroskeem.orion:api:LATEST'
```

Maven:
```xml
<dependency>
    <groupId>eu.mikroskeem.orion</groupId>
    <artifactId>api</artifactId>
    <version>LATEST</version>
</dependency>
```

You can use version formatted as `VERSION-HASH` as well, if you'd like to depend
on specific version (like `0.0.1-406d38a`)