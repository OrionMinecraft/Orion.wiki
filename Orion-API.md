# API

Repository contains sources & javadoc jar as well

## Repository
Gradle:
```
repositories {
    maven {
        url "http://dl.bintray.com/mikroskeem/mikroskeem-repo"
    }
}
```

Maven:
```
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
```
compile 'eu.mikroskeem.orion:api:LATEST'
```

Maven:
```
<dependency>
  <groupId>eu.mikroskeem.orion</groupId>
  <artifactId>api</artifactId>
  <version>LATEST</version>
</dependency>
```

You can use version formatted as `VERSION-HASH` as well, if you'd like to depend
on specific version (like `0.0.1-406d38a`)