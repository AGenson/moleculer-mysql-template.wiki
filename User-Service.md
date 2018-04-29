# User Service

As for the **Auth** service, all the actions are secured from wrong usage. Some function needs a logged user, or some priviledge. **The following actions secure themselves from those mistakes if the authentification is wrongly managed in the API Gateway.**

Possible user roles needs to be define as follows: (**ADMIN** and **USER** are the default roles, NOT to be touched)
```js
const Roles = ["ADMIN", "USER"];
```

---

### create
Create a new user account, with `USER` as the default role.

| Property   | Type     | Description                               |
| :--------: | :------: | ----------------------------------------- |
| `username` | `String` | Username of the user (**Must be Unique**) |
| `password` | `String` | Password of the user                      |

---

### getAll
:exclamation:**Need a user to be logged**:exclamation:

Will search for all the existing users and get primary information about them.

---

### get
:exclamation:**Need a user to be logged**:exclamation:

Will search for and get information about a specific user. If the logged user seeks to get information about its own account, the function will return all information about his account. Otherwise the function will return only primary information about the searched user.

| Property   | Type     | Description          |
| :--------: | :------: | -------------------- |
| `username` | `String` | Username of the user |

---

### count
Count the number of users in the database.

---

### changeInfo
:exclamation:**Need a user to be logged**:exclamation:

Will change the user's information from his account. The parameters are to be adapted depending to the user information fields. The **username** can also be changed here, but if so you need to manage UNIQUE property errors. **The password is not to be changed here.**

| Property | Type     | Description          |
| :------: | :------: | -------------------- |
| `age`    | `Number` | Username of the user |
| ...      | -        | To be adapted        |

---

### changePassword
:exclamation:**Need a user to be logged**:exclamation:

W