# Errors handling (from service)

The adapter will manage the format of the response, as described in [functions](https://github.com/AGenson/moleculer-mysql-template/wiki/Functions) or [errors handling](https://github.com/AGenson/moleculer-mysql-template/wiki/Errors-handling).

But you do not especially went your client to see all those formatted responses. So here is an implementation of what could be a modulable solution.

---

## Receiving function response
Responses will be **Promises**. So the simple way of receiving the response in a service action is:
```js
getAll: {
	params: {

	},
	handler(ctx) {
		return this.DB_Table1.find(ctx)
			//.then( (res) => res )
			.catch( (err) => {
				if (err.name === 'Nothing Found')
					return this.requestError(CodeTypes.T1_NOTHING_FOUND);
				else
					return this.requestError(CodeTypes.UNKOWN_ERROR);
			});
	}
},
```