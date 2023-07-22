Gradle:

```kotlin
repositories {
    maven("https://repo.hibiscusmc.com/releases")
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
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>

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