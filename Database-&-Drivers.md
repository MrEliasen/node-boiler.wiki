## Database Component

It handles connecting to your MongoDB or MySQL/MariaDB. The following methods/propertes are available on the component:

| Method | Type | Parameters | Output |
| --- | --- | --- | --- |
| `.driver` | Property | - | Gives you access to the database driver used |
| `.connect()` | Method | - | Will attempt to establish a connection to the database, using the specified (.env) driver |

## Driver: MongoDB

Handles setting up connection(s) for your MongoDB. The following methods/propertes are available on the component:

| Method | Type | Parameters | Output |
| --- | --- | --- | --- |
| `.name` | Property | - | The name of the driver |
| `.connect()` | Method | - | Will attempt to establish a connection to the mongo database |

Models can be found in the models directory, relative to the MongoDB driver.

Models can be access anywhere in the application from `import modelName from 'mongo-models/modelname'`;

## Driver: MySQL

Handles setting up connection(s) for your MySQL/MariaDB. The following methods/propertes are available on the component:

| Method | Type | Parameters | Output |
| --- | --- | --- | --- |
| `.name` | Property | - | The name of the driver |
| `.connection` | Property | - | Once connected, the connection object will be assign to this property |
| `.setup()` | Method | - | Will load the content from the `./tables.sql` file and run each query |
| `.query()` | Method | - | Basically a wrapper for [.query()](https://www.npmjs.com/package/mysql#performing-queries) |
