The leaderboard will undoubtedly require the concept of a *User*, the initial design for which may include:

| Field         | Type    |
|---------------|---------|
| id            | UUID    |
| email         | String  |
| name          | String  |
| password      | String  |
| locked        | Boolean |
| lastLogin     | Date    |
| lastUpdatedBy | String  |
| lastUpdated   | Date    |
| createdDate   | Date    |
| isAdmin       | Boolean |

*Be mindful of protecting user passwords with best practices such as hashing and salting.*
