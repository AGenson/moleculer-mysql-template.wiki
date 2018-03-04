# updateMany
Update all entity corresponding to the given query

---

### Parameters
| Property | Type     | Default      | Description                                     |
| :------: | :------: | :----------: | ----------------------------------------------- |
| `ctx`    | `Object` | **required** | Will serve to call a service action: `ctx.call` |
| `query`  | `Object` | -            | Clause WHERE --> ex:  `{ age: { $lt: 5 } }`     |
| `update` | `Object` | **required** | Fields to update --> ex: { age: 10 }            |

---

### Return
**Type:** `Promise`

If the entities were updated successfully :
```js
// res = list of ids from entities updated
Promise.resolve({
	name: "Operation Successful",
	message: `Updates Done: ${res.length} element(s) updated`,
	data: res
});
```
Else (no entity found / an error occured) :
```js
Promise.reject({ ... });
```
*cf - details about [errors](https://github.com/AGenson/moleculer-mysql-template/wiki/Errors)*
