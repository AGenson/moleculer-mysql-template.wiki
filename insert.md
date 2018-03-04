# insert
Insert a new entity into the table of the database

---

### Parameters
| Property | Type     | Default      | Description                                           |
| :------: | :------: | :----------: | ----------------------------------------------------- |
| `ctx`    | `Object` | **required** | Will serve to call a service action: `ctx.call`       |
| `entity` | `Object` | **required** | Entity to insert --> ex: { username: "user", age: 5 } |

---

### Return
**Type:** `Promise`

If the entity was inserted successfully :
```js
// res = entity inserted
Promise.resolve({
	name: "Operation Successful",
	message: `Insert Done: element (id: ${res.id}) inserted in table`,
	data: res.id
});
```
Else (an error occured) :
```js
Promise.reject({ ... });
```
*cf - details about [errors](https://github.com/AGenson/moleculer-mysql-template/wiki/Errors)*
