![Moleculer logo](http://moleculer.services/images/banner.png)

# moleculer-mysql-template

Moleculer template for creating a secure web api, with a remote MySQL database, and a default account management.

**This template is based on [moleculer](https://github.com/moleculerjs/moleculer), using:**
- [moleculer-web](https://github.com/moleculerjs/moleculer-web)
- [moleculer-db](https://github.com/moleculerjs/moleculer-db)
- [sequelize](https://github.com/sequelize/sequelize)
- [mysql2](https://github.com/sidorares/node-mysql2)
- [password-hash](https://github.com/davidwood/node-password-hash)
- [JSON Web Token](https://github.com/auth0/node-jsonwebtoken) (JWT)

# Description

**This adapter overwrites the one from moleculer-db:**
- So less functionalities
- But some are added (like multi-table management per service).

For now the actions are very limited, but when understanding the adapter, you can change it to add your own features.

**It is more an example of usage than a template, but you can :**
- Change as you want the tables' model
- Create your own services (just be sure to keep the configuration described in [Usage](https://github.com/AGenson/moleculer-mysql-template/wiki/Usage))
- Change API routes to your own purpose (*cf - [moleculer-web](https://github.com/moleculerjs/moleculer-web)* for more details)

**New**
- Securing the API with an authentification process (password / tokens)
- Create, manage or delete user accounts
- ADMIN priviledge management