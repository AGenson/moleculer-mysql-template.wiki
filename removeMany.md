# removeMany
Remove several entities with the given query

---

### Parameters
| Property | Type     | Default      | Description                                     |
| :------: | :------: | :----------: | ----------------------------------------------- |
| `ctx`    | `Object` | **required** | Will serve to call a service action: `ctx.call` |
| `query`  | `Object` | -            | Clause WHERE --> ex:  `{ age: { $lt: 5 } }`     |

---

### Return
**Type:** `Promise`

If the entities were removed successfully :
```js
// res = number of entities removed
Promise.resolve({
	name: "Operation Successful",
	message: `Delete Complete: ${res} element(s) deleted`,
	data: res
});
```
Else (an error occured) :
```js
Promise.reject({ ... });
```
*cf - details about [errors](https://github.com/AGenson/moleculer-mysql-template/wiki/Errors)*
