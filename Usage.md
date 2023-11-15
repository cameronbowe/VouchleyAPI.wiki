# Usage
Let's use Vouchley's API within your project.

## Users
<details>
<summary>How do I retrieve a user by their ID?</summary>

<br>
You can retrieve a user by their ID by using the following code.

If this method fails, it will throw a Vouchley Exception.

This uses an external API, therefore you should handle any necessary logic around this code to make this thread-safe.

Method One _(Using the main utility class)_

```java
final VouchleyUser user = VouchleyAPI.getUserById(uuid); //Get the user by their id.
```

Method Two _(Using the user class directly)_
```java
final VouchleyUser user = VouchleyUser.getById(uuid); //Get the user by their id.
```

</details>

<details>
<summary>How do I retrieve a user by their username?</summary>

<br>
You can retrieve a user by their ID using the following code.

If this method fails, it will throw a Vouchley Exception.

This uses an external API, therefore you should handle any necessary logic around this code to make this thread-safe.

Method One _(Using the main utility class)_

```java
final VouchleyUser user = VouchleyAPI.getUserByUsername(string); //Get the user by their username.
```

Method Two _(Using the user class directly)_
```java
final VouchleyUser user = VouchleyUser.getByUsername(string); //Get the user by their username.
```

</details>

<details>
<summary>What can I do with a user?</summary>

<br>
You can use the following methods with a Vouchley User object.

```java
final VouchleyUser user = VouchleyAPI.getUserByUsername(string); //Retrieve the Vouchley User (Using whatever method you prefer).

final UUID id = user.getId(); //Allows you to retrieve the user's id.
final String title = user.getTitle(); //Allows you to retrieve the user's title.
final String username = user.getUsername(); //Allows you to retrieve the user's username.
final String discordId = user.getDiscordId(); //Allows you to retrieve the user's discord id (May be empty).
final String displayName = user.getDisplayName(); //Allows you to retrieve the user's display name (May be empty).
final String avatarURL = user.getAvatarURL(); //Allows you to retrieve the user's avatar URL (May be the default Vouchley avatar).
final Double totalValueTraded = user.getTotalValueTraded(); //Allows you to retrieve the user's total value traded.
final Integer averageRating = user.getAverageRating(); //Allows you to retrieve the user's average rating.
final List<VouchleyUserReview> reviews = user.getReviews(); //Allows you to retrieve the user's reviews (May be an empty list).
final List<Integer> donatorBadges = user.getDonatorBadges(); //Allows you to retrieve the user's donator badges (May be an empty list).
```

</details>

## User Reviews

<details>
<summary>How do I retrieve a user's review by its ID?</summary>

<br>
You can retrieve a user's review via its ID by using the following code.

If this method fails, it will throw a Vouchley Exception.

This uses an external API, therefore you should handle any necessary logic around this code to make this thread-safe.

Method One _(Using the main utility class)_

```java
final VouchleyUserReview review = VouchleyAPI.getUserReviewByID(uuid); //Get the user review by its id.
```

Method Two _(Using the user class directly)_
```java
final VouchleyUserReview review = VouchleyUserReview.getById(uuid); //Get the user review by its id.
```

</details>

<details>
<summary>What can I do with a user review?</summary>

<br>
You can use the following methods with a Vouchley User Review object.

```java
final VouchleyUserReview review = VouchleyAPI.getUserReviewById(id); //Retrieve the Vouchley User Review (Using whatever method you prefer).

final UUID id = review.getId(); //Allows you to retrieve the review's id.
final UUID sender = review.getSender(); //Allows you to retrieve the review's sender.
final UUID receiver = review.getReceiver(); //Allows you to retrieve the review's receiver.
final Long timeSent = review.getTimeSent(); //Allows you to retrieve the review's time sent.
final Integer rating = review.getRating(); //Allows you to retrieve the review's rating.
final Double value = review.getValue(); //Allows you to retrieve the review's value.
final String reply = review.getReply(); //Allows you to retrieve the review's reply.
final String message = review.getMessage(); //Allows you to retrieve the review's message.
final String product = review.getProduct(); //Allows you to retrieve the review's product.
final String platform = review.getPlatform(); //Allows you to retrieve the review's platform.
```

</details>

## Exceptions

If any error is encountered, the `VouchleyException.class` is utilized and will be thrown.

There's nothing particularly special about the exception, it just serves as an effective way to distinguish our exceptions.