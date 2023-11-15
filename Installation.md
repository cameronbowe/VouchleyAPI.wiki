# Installation
Let's get Vouchley's API installed within your project.

<details>
<summary>Gradle (Groovy)</summary>

<br>
Add the following line to your repositories.

```gradle
maven { url 'https://jitpack.io' }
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
maven("https://jitpack.io")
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
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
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