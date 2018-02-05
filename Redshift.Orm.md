# Introduction

The ORM aims to simplify and standardize interaction with model objects. The library provides a base object `EntityObject<T>` which you can derive the root of your data objects from, a migration engine that can perform structural operations on your backend, and a script to help you generate these migration classes.

# Model Setup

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

# Transactions

# Migrations