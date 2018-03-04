# count
Count the entities found corresponding to the given query

---

### Parameters
| Property | Type     | Default      | Description                                                       |
| :------: | :------: | :----------: | ----------------------------------------------------------------- |
| `ctx`    | `Object` | **required** | Will serve to call a service action: `ctx.call`                   |
| `query`  | `Object` | **required** | Clause WHERE --> ex:  `{ username: "username", age: { $lt: 5 } }` |

---

### Return
**Type:** `Promise`

If entities were found :
```js
// res = number of entity found
Promise.resolve({
	name: "Operation Successful",
	message: `Search Complete: ${res} element found`,
	data: res
});
```
Else (nothing found / an error occured) :
```js
Promise.reject({ ... });
```
*cf - details about [errors](https://github.com/AGenson/moleculer-mysql-template/wiki/Errors)*
