# Constructor
| Property | Type             | Default      | Description                                      |
| :------: | :--------------: | :----------: | ------------------------------------------------ |
| `table`  | `String`         | **required** | Name of the wanted table (defined in ./src/fixtures/database_template/models/index.js) |
| `filter` | `Array.<String>` | all columns  | Default filter for search (columns of the table) |

- It will verify that the table name exists
- Filter not required: it will put a default one itself (all the columns)
- If provided, the filter will be checked (columns from table)