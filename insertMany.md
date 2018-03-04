# insertMany
Insert several entities into the table of the database

---

### Parameters
| Property   | Type             | Default      | Description                                                    |
| :--------: | :--------------: | :----------: | -------------------------------------------------------------- |
| `ctx`      | `Object`         | **required** | Will serve to call a service action: `ctx.call`                |
| `entities` | `Array.<Object>` | **required** | Entities to insert --> ex: [{ username: "user", age: 5 }, ...] |

---

### Return
**Type:** `Promise`

If the entities were inserted successfully :
```js
// res = list of ids from entities inserted
Promise.resolve({
	name: "Operation Successful",
	message: `Inserts Done: ${res.length} element(s) inserted in table`,
	data: res
});
```
Else (an error occured) :
```js
Promise.reject({ ... });
```
*cf - details about [errors](https://github.com/AGenson/moleculer-mysql-template/wiki/Errors)*
