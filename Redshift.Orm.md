# Introduction

The ORM aims to simplify and standardize interaction with model objects. The library provides a base object `EntityObject<T>` which you can derive the root of your data objects from, a migration engine that can perform structural operations on your backend, and a script to help you generate these migration classes.

# Database Session

The `DatabaseSession` singleton is used to create and maintain your connection to the database throughout the lifetime of the application. Somewhere at the startup of your application (perhaps the bootstrapper) you would want to call the `CreateConnector()` method by supplying it the credentials for your connection. Here is a sample:

```csharp
try
{
	Logger.Info("Initializing database connection...");

	// Create the connection
	DatabaseSession.Instance.CreateConnector("localhost", 5432, "myDb", "myDbuser", "pass", ConnectorType.Postgresql);
	
	Logger.Info("Database connected...");
}
catch (Exception ex)
{
	Logger.Error(ex, "Failed to establish database connected...");
}
```
Normally your connection details would come from some external configuration file.

## Available Connector Types

- PostgreSQL
- MySQL *coming soon*

Once the connector has been created, all the model manipulation and query methods as well as connector methods themselves will be available throughout the application lifetime.

The `DatabaseSession` can also be used to interact with the database directly and manage transactions, but more on that later in the Migrations and Transactions sections.

# Model Setup

The main base object, as mentioned is `EntityObject<T>`. All your model object should derive from it (possibly through another common base class). The general rule is that abstract derived classes should stay generic, and the concrete classes pass themselves up. This ensures proper cast returns from the manipulation methods and queries.

```csharp
namespace MyProject.Model
{
    using System;
    using Redshift.Orm.EntityObject;

    public abstract class BaseThing<T> : EntityObject<T>, IMyProjectBaseObject where T: IEntityObject
    {
        public Guid Uuid { get; set; }

        public DateTime ModifiedOn { get; set; }
    }

    public class MyObjectA : BaseThing<MyObjectA>
    {
        // ...
    }
}
```
Note that the base object also implements `IMyProjectBaseObject`. This is not necessary but generally a good practice so that you have a base interface that fis your application.
 
# Persistence Options

## Object Options
By default the name of the database table that the object gets saved to is the lowercase version of the class name:

```csharp
using System;
using Redshift.Orm.EntityObject;

namespace Redshift.Sample.Model
{
    public class User : EntityObject<User>
    {
        public Guid Uuid { get; set; }

        public string Username { get; set; }

        public string Password { get; set; }

        public string Email { get; set; }
    }
}

```
The above class will be persisted in a table called `user` with the property called `Uuid` being the primary key of the table. It is possible to change this by overriding a few properties as demonstrated in the following:

```csharp
using Redshift.Orm.EntityObject;

namespace Redshift.Sample.Model
{
    public class User : EntityObject<User>
    {
        [IgnoreDataMember]
        public override string TableName => "people";

        [IgnoreDataMember]
        public override string PrimaryKey => "Id";

        public int Id { get; set; }

        public string Username { get; set; }

        public string Password { get; set; }

        public string Email { get; set; }
    }
}
```
Note the use of the `[IgnoreDataMember]` attribute on these meta properties. They signify that that the data is not persisted, thus the table will not have these columns. This attribute also ensures these properties do not get serialized. In the above example, the object now gets saved to the table called `people` and the property called `Id` is used as the PK. Note that the type of the property does not matter and will be handled.

## Property Options

There is an alternative attribute that can stop persistence of properties: `[DbIgnore]`, as shown below:

```csharp
        ...
        [DbIgnore]
        public string Password { get; set; }
        ...
```
The difference with using the `[IgnoreDataMember]` is that `[DbIgnore]` does not stop serialization of the property.

By default name of the property columns is the lowercase name of the property. There is also a way to override this.

```csharp
        ...
        [EntityColumnNameOverride("electronicmail")]
        public string Email { get; set; }
        ...
```

# Object Manipulation

Every object deriving from `EntityObject<T>` has two methods that help with persistence:

```csharp
        /// <summary>
        /// Creates or update an instance of this object in the database. All properties are written.
        /// </summary>
        /// <param name="userUuid">
        /// The uuid of the user that has called this method.
        /// </param>
        /// <param name="ignoreNull">
        /// If set to true will not submit explicitly set values.
        /// </param>
        /// <param name="transaction">
        /// The transaction object.
        /// </param>
        /// <returns>
        /// The <see cref="IEntityObject"/> that is saved.
        /// </returns>
        virtual IEntityObject Save(Guid? userUuid = null, bool ignoreNull = false, object transaction = null)
```
and
```csharp
        /// <summary>
        /// The deletes this object from the database.
        /// </summary>
        /// <param name="transaction">The transaction object.</param>
        virtual void Delete(object transaction = null)
```
The `Save()` method will persist the object (insert or update, if it already exists). Provide the transaction object to have transactional safety. More on this below. The `ignoreNull` argument will make the connector completely ignore the properties of the object that are set to null.

The `Delete()` method removes the object from the database.

Both methods are overridable so you can adjust the behavior in your own base classes. Simple use of these methods:

```csharp
var user = new User
{
    Username = "alex",
    Password = "123",
    Email = "bla@bla.com"
};

// saves the user
user.Save();

// update the user
user.Username = "alexv";
user.Save();

// delete the user
user.Delete();
```
# Queries
All model object get a few static methods that help with querying from the persistence layer:

```csharp
// gets all instances of User
var users = User.All();

// gets all instances of User ordered
var usersOrder = User.All(typeof(User).GetProperty("Username"), orderDescending: true);

// gets user with Id 1
var user1 = User.Find(1);

// gets the first 10 users ordered by decending Username
var usersLimit = User.Subset(10, 0, typeof(User).GetProperty("Username"), true);

// simple where
var userWhere1 = User.Where(typeof(User).GetProperty("Username"), "=", "alexv");

// simple where with limit
var userWhereLimit = User.Where(typeof(User).GetProperty("Username"), "=", "alexv", limit: 10, offset: 10, orderBy: typeof(User).GetProperty("Email"), orderDescending: false);

// where clause containers, any number of values can be provided and by default the OR statement is considered between each value. Setting IsUsingAndConditionBetweenValues to true changes the behavior
var whereClause1 = new WhereQueryContainer()
{
	Comparer = "=",
	Property = typeof(User).GetProperty("Email"),
	IsUsingAndConditionBetweenValues = false,
	Value = new List<object>() { "bla@bla.com", "some@email.com" }
};

var whereClause2 = new WhereQueryContainer()
{
	Comparer = ">",
	Property = typeof(User).GetProperty("Id"),
	Value = new List<object>() { 1 }
};

// complex where, similarly can be used with limits
var userWhere2 = User.Where(new List<IWhereQueryContainer> { whereClause1, whereClause2 });

// count all users
var userCount = User.Count();

// count number of users where conditions are met
var userCountWhere = User.CountWhere(new List<IWhereQueryContainer> { whereClause1, whereClause2 });

// gets a clean User object
var template = User.Template();
```
They are:
- `All()` - Gets all instance in the database. Caller can supply property to order the query with.
- `Find()` - Gets the instance by primary key value. The object should be of the type declared as the type of the property pointed at by the `PrimaryKey` property of the object.
- `Subset()` - Gets a limited subset of records. It is usual to specify the property to order the records by and whether the order is ascending or descending, if not supplied the returned records will be unpredictable. The arguments are:
   - `limit` - number of records to return.
   - `offset` - number of records to skip from the top.
   - `orderBy` - the property to order by.
   - `orderDescending` - a bool indicating whether the order is ascending or descending.
- `Where()` - supply a predicate for returned rows. A simple one property version as well as a more complex version with compund booleans is available. Further discussed below. Limit arguments as above can be optionally used.

- `Count()` - returns total number of records. Can be slow!
- `CountWhere()` - returns count of rows meeting the predicate.
- `Template()` - returns a new clean instance of the object. Similar to using `new T()`

## Where Statements

As demonstrated above, there is a way to specify conditionals by the use of the `WhereQueryContainer` class. Providing a well formed list of these containers to the `Where()` method will help you quickly narrow down your search and feeds directly into filtering in Redshift.Api.

Each container works on a single property. By providing the list of values you will effectively combine an `OR` statement for that particular property. Lets see an easy example:

```csharp
var whereClause1 = new WhereQueryContainer()
{
	Comparer = "=",
	Property = typeof(User).GetProperty("Email"),
	IsUsingAndConditionBetweenValues = false,
	Value = new List<object>() { "bla@bla.com", "some@email.com" }
};

// complex where, similarly can be used with limits
var userWhere2 = User.Where(new List<IWhereQueryContainer> { whereClause1 });
```
effectively translates into the following SQL query:

```sql
SELECT * FROM user WHERE email=bla@bla.com OR email=some@email.com;
```
Flipping `IsUsingAndConditionBetweenValues` to `true` will change that to:

```sql
SELECT * FROM user WHERE email=bla@bla.com AND email=some@email.com;
```
The above example does not make much sense of course, but consider a case where the comparer is `<>` and you will see the possibilities.

Combining containers into a list makes a union (`AND`) operation between them. Consider the example:
```csharp
var whereClause1 = new WhereQueryContainer()
{
	Comparer = "=",
	Property = typeof(User).GetProperty("Email"),
	IsUsingAndConditionBetweenValues = false,
	Value = new List<object>() { "bla@bla.com", "some@email.com" }
};

var whereClause2 = new WhereQueryContainer()
{
	Comparer = ">",
	Property = typeof(User).GetProperty("Id"),
	Value = new List<object>() { 1 }
};

// complex where, similarly can be used with limits
var userWhere2 = User.Where(new List<IWhereQueryContainer> { whereClause1, whereClause2 });
```
This translates to:
```sql
SELECT * FROM user WHERE (email=bla@bla.com OR email=some@email.com) AND (id>1);
```
The booleans within the individual containers get executed first.
# Transactions
For transactional safety you can use the `DatabaseSession` object to create and commit `transaction` objects. These objects can be passed into any operation either on the object or the connector to group these operations. All the operations get executed on the transaction commit, and if one fails, they all fail.

```csharp
var template = User.Template();

var existingUser = User.Find(2);

var transaction = DatabaseSession.Instance.CreateTransaction();

// create columns
DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("FirstName"), template, transaction); 

// create primary key
DatabaseSession.Instance.Connector.CreatePrimaryKeyConstraint(template, transaction);

existingUser.Delete(transaction: transaction);

// commit transaction
DatabaseSession.Instance.CommitTransaction(transaction);
```
# Migrations
Database migrations are supported out of the box as the standard mechanism to build up and seed your database structure. Migration classes are special classes deriving from `MigrationBase` class. __The migration classes should not be created manually but rather using the custom Powershell script described below!__

You always start with a entirely clean database. The migration engine should be started by the application after the connector was made (usually in the bootstrapper).

```csharp
MigrationEngine.Migrate();
```
When the application starts it checks its list of migrations against the ones it finds in the migration table in the database. If any are missing, it attempts to apply them.

## Generating Migration Templates
The migration class templates are generated by a Powershell script that gets installed when you add a dependency on *Redshift.Orm* (restart of VS might be required).

To create a new migration file open the Package Manager Console (ensure that the default project is selected correctly) and use the following command:

```powershell
New-MigrationFile [-name] <string> [[-version] <string>] [-Verbose]
```
Where the name string is a descriptive name of the description. The version string specifies the version that this migration is targeted for. Must be in two or 3 digit dot format: 1.0.3 Default: 1.0.0"

Specify `-Verbose` to get more output.

Sample:

```
New-MigrationFile MyNewMigration 2.3.4
```
This will generate the correctly formatted class file in a folder called `Migrations` in that project's root. When you run this command for the first time it will also generate a complete migration that creates the necessary infrastructure in the database for storing Migrations themselves.

## Migration Class Structure

In principle a generic Migration class will look like this:

```csharp
namespace Redshift.Sample.Migrations
{
    using System;

    using Redshift.Orm.Database;

    /// <summary>
    /// The purpose of the <see cref="MyNewMigration"/> migration is to ....
    /// </summary>
    internal class MyNewMigration : MigrationBase
    {
        /// <summary>
        /// Gets the unique <see cref="Guid"/> of the <see cref="IMigration"/>. This must be generated pre-compile time.
        /// </summary>
        public override Guid Uuid 
        {
            get 
            { 
                return Guid.Parse("6e58bd25-5bf2-43d7-88de-ffeb89036cf7"); 
            }
        }

        /// <summary>
        /// Gets the name of the <see cref="IMigration"/>.
        /// </summary>
        public override string Name
        {
            get 
            { 
                return this.GetType().Name; 
            }
        }

        /// <summary>
        /// Gets the full name of the migration. The full name of a migration is the <see cref="IMigration.Name"/> property
        /// prepended with a long date. This is done for sorting purposes.
        /// </summary>
        public override string FullName
        {
            get
            {
                return string.Format("{0}_{1}", "20180126121430", this.Name);
            }
        }

        /// <summary>
        /// Gets the description.
        /// </summary>
        public override string Description
        {
            get 
            { 
                return "Some description here."; 
            }
        }

        /// <summary>
        /// Gets the version this migration belongs to
        /// </summary>
        public override Version Version
        {
            get
            {
                return new Version(2, 3, 4);
            }
        }

        /// <summary>
        /// The method that executes to apply a migration.
        /// </summary>
        public override void Migrate()
        {
            // what to do to migrate
        }

        /// <summary>
        /// The method that executes if a migration fails.
        /// </summary>
        /// <remarks>To be used in case of migration failure. If the migration is fully transactioned, then this can be overriden and left blank. If it is not, then you can safely run this.Reverse().</remarks>
        public override void MigrationReset()
        {
            // what to do in case of migration fail
        }

        /// <summary>
        /// The method that executes if a migration needs to be rolled back.
        /// </summary>
        public override void Reverse()
        {
            // what to do to roll back the migration
        }

        /// <summary>
        /// The seeds the database if needed. This method can be left empty.
        /// </summary>
        public override void Seed()
        {
            // any required seeding
#if DEBUG

#endif
        }

        /// <summary>
        /// Checks whether the migration should execute.
        /// </summary>
        /// <returns>True if the migration should run.</returns>
        public override bool ShouldMigrate()
        {
            // migration condition
            return base.ShouldMigrate();
        }
    }
}
```
The important bits of the migration class:
- It should derive from `MigrationBase`.
- It should have a unique `Guid` identifier.
- It should be called descriptively: `CreateSomeTableAndFillSomeValues` describes in the name what the migration does. The migration Name is then the name of the class.
- The full name of the migration should contain a timestamp of when it was generated. This is then how it is sorted in the list of migrations and defines the order in which they are applied.
- Add a good description. This gets saved into the migration table.
- Version the migration. It is possible to roll back to certain versions.

Methods:
- `Migrate()` - what to do to perform the migration.
- `MigrationReset()` - what to do if migration fails to apply, if anything. Usually if the migration is transaction safe, nothing should need to be added here.
- `Reverse()` - what needs to be done to reverse the migration if it was successfully applied. If the migration was to create a table, this should contain removing of that table.
- `Seed()` - Put here any actions of adding data. This is performed after the migration is performed successfully.
- `ShouldMigrate()` - Conditions that should be met in order to proceed with applying the migration. If this returns `false` the migration is not applied. BY default the only check is the existence of the the migration in the migration table. The migration is added there only when it is applied successfully.

Utilize the `DatabaseConnector` methods to build up your database. Here is an example of a `Migrate()`, `Reverse()` and `Seed()`:

```csharp
/// <summary>
/// The method that executes to apply a migration.
/// </summary>
public override void Migrate()
{
	var template = User.Template();
	DatabaseSession.Instance.Connector.CreateTable(template);

	var transaction = DatabaseSession.Instance.CreateTransaction();

	// create columns
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("CreatedOn"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("CreatedOn"), template, transaction);
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("Email"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("Email"), template, transaction);
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("FullName"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("FullName"), template, transaction);
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("IsActive"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("IsActive"), template, transaction);
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("IsDeprecated"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("IsDeprecated"), template, transaction);
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("ModifiedOn"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("ModifiedOn"), template, transaction);
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("Usergroup"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("Usergroup"), template, transaction);
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("Username"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("Username"), template, transaction);
	DatabaseSession.Instance.Connector.CreateColumn(template.GetType().GetProperty("Uuid"), template, transaction); 
	DatabaseSession.Instance.Connector.CreateNotNullConstraint(template.GetType().GetProperty("Uuid"), template, transaction);

	// create primary key
	DatabaseSession.Instance.Connector.CreatePrimaryKeyConstraint(template, transaction);

	// commit transaction
	DatabaseSession.Instance.Connector.CommitTransaction(transaction);
}

/// <summary>
/// The method that executes if a migration needs to be rolled back.
/// </summary>
public override void Reverse()
{
	var template = User.Template();
	var transaction = DatabaseSession.Instance.CreateTransaction();
	DatabaseSession.Instance.Connector.DeleteTable(template, transaction);

	// commit transaction
	DatabaseSession.Instance.Connector.CommitTransaction(transaction);
}

/// <summary>
/// The seeds the database if needed. This method can be left empty.
/// </summary>
public override void Seed()
{
	var transaction = DatabaseSession.Instance.CreateTransaction();
	var adminUsergroup = new Usergroup(Guid.NewGuid())
	 {
		 ClaimStrings = new List<string> { Claim.All },
		 Name = "Administrator",
		 Description = "The administrator usergroup has permissions to do everything.",
		 IsDeprecated = false
	 };

	var readonlyUsergroup = new Usergroup(Guid.NewGuid())
	  {
		  Description = "A readonly usergroup.",
		  ClaimStrings = new List<string> { Claim.Some },
		  Name = "Readonly",
		  IsDeprecated = false,
	  };

	var adminPassword = "somesecurepass";
	var userPassword = "somesecurepass";

#if DEBUG

	// for testing
	adminPassword = "password";
	userPassword = "password";

#endif

	// seed default users
	var adminUser = new User(Guid.NewGuid())
	{
		IsDeprecated = false,
		Usergroup = adminUsergroup.Uuid,
		Password = adminPassword,
		Email = "admin@rheagroup.com",
		FullName = "Admin",
		Username = "admin",
		IsActive = true
	};

	adminUsergroup.Save(adminUser.Uuid, transaction: transaction);
	readonlyUsergroup.Save(adminUser.Uuid, transaction: transaction);
	adminUser.Save(adminUser.Uuid, transaction: transaction);

	// seed default users
	var readonlyUser = new User(Guid.NewGuid())
	{
		IsDeprecated = false,
		Usergroup = readonlyUsergroup.Uuid,
		Password = userPassword,
		Email = "user@rheagroup.com",
		FullName = "User",
		Username = "user",
		IsActive = true
	};

	readonlyUser.Save(adminUser.Uuid, transaction: transaction);

#if DEBUG
	
	// in debug mode, create 10 more users.
	for (int i = 0; i < 10; i++)
	{
		// seed default users
		var adminUser1 = new User(Guid.NewGuid())
		{
			IsDeprecated = true,
			Usergroup = adminUsergroup.Uuid,
			Password = adminPassword,
			Email = $"test{i}@rheagroup.com",
			FullName = $"Admin{i}",
			Username = $"admin{i}",
			IsActive = false
		};
		
		adminUser1.Save(adminUser.Uuid, transaction: transaction);

		// seed default users
		var normalUser1 = new User(Guid.NewGuid())
		{
			IsDeprecated = true,
			Usergroup = readonlyUsergroup.Uuid,
			Password = userPassword,
			Email = $"testU{i}@rheagroup.com",
			FullName = $"User{i}",
			Username = $"user{i}",
			IsActive = false
		};

		normalUser1.Save(adminUser.Uuid, transaction: transaction);
	}
	
#endif

	DatabaseSession.Instance.CommitTransaction(transaction);
}
```

## Other MigrationEngine Methods

- `MigrationEngine.DropAllTables(string schemaName)` - drops all tables in the given schema. *VERY DANGEROUS METHOD AND SHOULD BE USED WITH CARE*.
- `MigrationEngine.Reset(string name = null, bool hard = false)` - resets one given migration identified by name. Hard reset indicates whether exceptions should be ignored.
- `MigrationEngine.ResetTo(Version version, bool hard = false)` - specify a version number to roll back to.