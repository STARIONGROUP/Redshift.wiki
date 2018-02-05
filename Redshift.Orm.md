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
        public override string TableName => "people";

        public override string PrimaryKey => "Id";

        public int Id { get; set; }

        public string Username { get; set; }

        public string Password { get; set; }

        public string Email { get; set; }
    }
}
```

## Property Options

# Object Manipulation

# Transactions

# Migrations