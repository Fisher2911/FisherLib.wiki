Gradle:

```kotlin
repositories {
    maven("https://repo.hibiscusmc.com/snapshots")
}

dependencies {
    // common library
    implementation("io.github.Fisher2911.FisherLib:common:v1.0.0-beta")
    // gui library
    implementation("io.github.Fisher2911.FisherLib:gui:v1.0.0-beta")
}
```

Maven:

```xml
<repository>
  <id>hmc-repo-releases</id>
  <name>HibiscusMC Repository</name>
  <url>https://repo.hibiscusmc.com/releases</url>
</repository>

<dependency>
    <groupId>io.github.Fisher2911.FisherLib</groupId>
    <artifactId>gui</artifactId>
    <version>v1.0.0-beta</version>
</dependency>

<dependency>
    <groupId>io.github.Fisher2911.FisherLib</groupId>
    <artifactId>common</artifactId>
    <version>v1.0.0-beta</version>
</dependency>
```