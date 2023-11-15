# Installation
Let's get Vouchley's API installed within your project.

**PLEASE WAIT UNTIL THIS IS UPLOADED TO THE MAVEN CENTRAL TO IMPLEMENT INTO YOUR PROJECTS, A TICKET IS CURRENTLY OPEN AND IT WILL BE ADDED SOON!**

<details>
<summary>Gradle (Groovy)</summary>

<br>
Add the following line to your repositories.

```gradle
mavenCentral()
```

Add the following line to your dependencies.

Replace **version** with your desired version in [releases](https://github.com/cameronbowe/VouchleyAPI/releases).

```gradle
implementation 'com.github.cameronbowe:VouchleyAPI:version'
```

</details>

<details>
<summary>Gradle (KTS)</summary>

<br>
Add the following line to your repositories.

```gradle.kts
mavenCentral()
```

Add the following line to your dependencies.

Replace **version** with your desired version in [releases](https://github.com/cameronbowe/VouchleyAPI/releases).

```gradle.kts
implementation("com.github.cameronbowe", "VouchleyAPI", "version")
```

</details>

<details>
<summary>Maven</summary>

<br>
Add the following line to your repositories.

```xml
<repositories>
    <repository>
        <id>central</id>
        <url>https://repo1.maven.org/maven2</url>
        <name>Maven Central Repository</name>
    </repository>
</repositories>
```

Add the following line to your dependencies.

Replace **version** with your desired version in [releases](https://github.com/cameronbowe/VouchleyAPI/releases).

```xml
<dependency>
    <groupId>com.github.cameronbowe</groupId>
    <artifactId>VouchleyAPI</artifactId>
    <version>version</version>
</dependency>
```

</details>