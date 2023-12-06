# Installation 

Let's get Vouchley's API installed within your project.

![](https://img.shields.io/github/v/tag/cameronbowe/VouchleyAPI?style=for-the-badge&logoColor=white&label=Latest%20Release&labelColor=rgb(81%2C%2081%2C%2081)&color=rgb(124%2C%20124%2C%20124))

<details>
<summary>Gradle (Groovy)</summary>

<br>
Add the following line to your repositories.

Make sure to add this **above** your Maven Central repository as it will attempt to use the broken version on there.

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

Make sure to add this **above** your Maven Central repository as it will attempt to use the broken version on there.

```gradle.kts
maven("https://software.cameronbowe.net/public")
```

<br>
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

Make sure to add this **above** your Maven Central repository as it will attempt to use the broken version on there.

```xml
<repository>
    <id>net.cameronbowe</id>
    <url>https://software.cameronbowe.net/public</url>
</repository>
```

<br>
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