# removeAll
Remove all entities from the table

---

### Parameters
| Property | Type     | Default      | Description                                     |
| :------: | :------: | :----------: | ----------------------------------------------- |
| `ctx`    | `Object` | **required** | Will serve to call a service action: `ctx.call` |

---

### Return
**Type:** `Promise`

If the entities were removed successfully :
```js
Promise.resolve({
	name: "Operation Successful",
	message: `Delete Complete`
});
```
Else (an error occured) :
```js
Promise.reject({ ... });
```
*cf - details about [errors](https://github.com/AGenson/moleculer-mysql-template/wiki/Errors)*
