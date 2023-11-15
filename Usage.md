# Usage
Let's use Vouchley's API within your project.

## Users
<details>
<summary>How do I retrieve a user by their ID?</summary>

<br>
You can retrieve a user by their ID by using the following code.

This uses an external API, therefore you should handle any necessary logic around this code to make this thread-safe.

Method One _(Using the main utility class)_

```java
final VouchleyUser vouchleyUser = VouchleyAPI.getUserById(uuid);
```

Method Two _(Using the user class directly)_
```java
final VouchleyUser vouchleyUser = VouchleyUser.getById(uuid);
```

</details>

<details>
<summary>How do I retrieve a user by their username?</summary>

<br>
You can retrieve a user by their ID using the following code.

This uses an external API, therefore you should handle any necessary logic around this code to make this thread-safe.

Method One _(Using the main utility class)_

```java
final VouchleyUser vouchleyUser = VouchleyAPI.getUserByUsername(string);
```

Method Two _(Using the user class directly)_
```java
final VouchleyUser vouchleyUser = VouchleyUser.getByUsername(string);
```

</details>

## User Reviews

<details>
<summary>How do I retrieve a user's review by its ID?</summary>

<br>
You can retrieve a user's review via its ID by using the following code.

This uses an external API, therefore you should handle any necessary logic around this code to make this thread-safe.

Method One _(Using the main utility class)_

```java
final VouchleyUserReview vouchleyUserReview = VouchleyAPI.getUserReviewByID(uuid);
```

Method Two _(Using the user class directly)_
```java
final VouchleyUserReview vouchleyUserReview = VouchleyUserReview.getById(uuid);
```

</details>