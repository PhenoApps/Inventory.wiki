
<img src="samples.png" alt="sample table" align="right" />

One of the two ways Inventory [persists state](https://en.wikipedia.org/wiki/Persistence_(computer_science)) is by storage in a [SQLite](https://en.wikipedia.org/wiki/SQLite) table named `samples` and described by the [entity-relationship](https://en.wikipedia.org/wiki/Entity–relationship_model) diagram to the right.

The other way Inventory persists state is by storage provided by [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html).  Inventory persists the strings `FirstName` and `LastName`, the boolean `ignoreScale`, and the integer `UpdateVersion`.
