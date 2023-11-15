# Usage
Let's use Vouchley's API within your project.

## Users

<details>
<summary>How do I retrieve a user by their ID?</summary>

<br>
You can retrieve a user by using the following code.

This uses an external API, therefore you should handle any necessary logic around this code to make this thread-safe.

Method One _(Using the main utility class)_

```java
final VouchleyUser vouchleyUser = VouchleyAPI.getUserById(uuid);
```

Method Two _(Using the user class directly)_
```java
final VouchleyUser vouchleyUser = VouchleyUser.getUserById(uuid);
```

</details>

<details>
<summary>How do I retrieve a user by their username?</summary>

<br>
You can retrieve a user by using the following code.

This uses an external API, therefore you should handle any necessary logic around this code to make this thread-safe.

Method One _(Using the main utility class)_

```java
final VouchleyUser vouchleyUser = VouchleyAPI.getUserByUsername(uuid);
```

Method Two _(Using the user class directly)_
```java
final VouchleyUser vouchleyUser = VouchleyUser.getUserByUsername(uuid);
```

</details>

## User Reviews
Find the specifics of what a review contains and how to retrieve one on the [User Reviews](IDKYET) wiki.