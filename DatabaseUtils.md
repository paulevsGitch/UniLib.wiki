## Module Description

module name: unilib-database-utils

Database Utils is a module focused on database management.
Different database operations were implemented as builders (from database creation up to requests for insers), this should make code easier to read and write.
All builders use single mutable instance and should have good perfomance.

### Data Handlers

Data handlers are special classes that store tables of database (or several databases) and manage
requests to these tables.

To create a data handler you need to use `DataHandlerBuilder` class:

```java
DataHandlerBuilder builder = DataHandlerBuilder.start(plugin, name, DatabaseType.PLUGIN); // starting new building process
builder.makeTable("superTable").addColumn("coolData", DataType.VARCHAR, 255).addColumn("dataCoolness", DataType.FLOAT).build(); // creating a simple table
DataHandler storage = builder.build(); // complete handler
```

In this example we create a `DataHandler` with one table inside named `superTable`, which contains two columns: `coolData` that stores String and `dataCoolness` that stores floats.
There are many different data types that you can store in tables, all they are members of `DataType` enum. Some types can have `size` argument, in that case column in table will have
specific data size (for example `addColumn("coolData", DataType.VARCHAR, 255)` will create a column for String with 255 characters length).

Data handler can be created for 3 database types: PLUGIN, WORLD and CUSTOM (`DatabaseType` enum). PLUGIN database will be located inside plugin folder and will be equal for all singleplayer worlds,
WORLD database will be located insode current world folder (each world will have unique database for singleplayer), CUSTOM will use database name as a path for database.

After data handler was created you can call different methods to work with its tables:

```java
storage.startInsert("superTable").add("coolData", "I''m a data!").add("dataCoolness", 10F).insert(); // Inserting value into table
ResultSet result = storage.query("superTable", "dataCoolness", 10F); // Get data from the table
```

You can also store Vectors and Quaternion in tables, they will be automatically converted into internal format and restored back.

Adding vectors and quaternoins in builder:

```java
builder.makeTable("objectData").addVectorColumn("position").addQuaternionColumn("rotation").build(); // adding position table
```

Set and get data:
```java
Vector3f position = new Vector3f(10, 5, -3); // Some position
Quaternion rotation = Quaternion.IDENTITY; // Some rotation

storage.startInsert("objectData").add("position", position).add("rotation", rotation).insert(); // Inserting value into table
ResultSet result = storage.query("objectData", "position", position); // Get object by position
Quaternion rotation2 = DataConvertor.getQuaternion(result, "rotation"); // Get stored object rotation
```

### Tables

`DataTable` is a class that stores information about table structure and can request its updates. While `DataHandler` contains information about multiple tables (the whole database or several databases) this
class operates with only one table in one database. It can be created with `DataTableBuilder`:

```java
DataTable table = DataTableBuilder.start(database, "superTable").addColumn("coolData", DataType.VARCHAR, 255).addColumn("dataCoolness", DataType.FLOAT).build();
```

Tables and Handlers have identical methosds to operate data, the only difference is that `DataHandler` methods accepts table name as the first argument.

It is suggested to use `DataHandler` to build data managment system instead of manually creating separate tables.

### Data Convertor

`DataConvertor` is a simple class that allows to convert different complex data types like Vectors or Quaternions into binary data and return them back into normal state.
It is used as utility class to make storage of these objects optimal. Tables and Handlers will transform objects automatically, you can just send these objects as
normal argumens:

```java
storage.startInsert("objectData").add("position", position).add("rotation", rotation).insert();
```

And you can get these objects from `ResultSet` by using some methods of this class:

```java
Quaternion rotation2 = DataConvertor.getQuaternion(result, "rotation"); // Get stored object rotation
```