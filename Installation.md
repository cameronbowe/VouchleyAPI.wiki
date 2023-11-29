# Installation
Let's get Vouchley's API installed within your project.

<details>
<summary>Gradle (Groovy)</summary>

<br>
Add the following line to your repositories.

```gradle
maven { url 'https://software.cameronbowe.net/public' }
```

Add the following line to your dependencies.

Replace **version** with your desired version in [releases](https://github.com/cameronbowe/VouchleyAPI/releases).

```gradle
implementation 'net.cameronbowe:VouchleyAPI:version'
```

</details>

<details>
<summary>Gradle (KTS)</summary>

<br>
Add the following line to your repositories.

```gradle.kts
maven("https://software.cameronbowe.net/public")
```

Add the following line to your dependencies.

Replace **version** with your desired version in [releases](https://github.com/cameronbowe/VouchleyAPI/releases).

```gradle.kts
implementation("net.cameronbowe", "VouchleyAPI", "version")
```

</details>

<details>
<summary>Maven</summary>

<br>
Add the following lines to your repositories.

```xml
<repository>
    <id>net.cameronbowe</id>
    <url>https://software.cameronbowe.net/public</url>
</repository>
```

Add the following lines to your dependencies.

Replace **version** with your desired version in [releases](https://github.com/cameronbowe/VouchleyAPI/releases).

```xml
<dependency>
    <groupId>net.cameronbowe</groupId>
    <artifactId>VouchleyAPI</artifactId>
    <version>version</version>
</dependency>
```

</details>