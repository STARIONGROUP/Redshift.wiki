The solution comes with a simple project that aims to demonstrate a simple practical example of Redshift in practice.

# Preparation

Create a PostgreSQL login role with the following credentials

Credential | Value
-----------|------------
*username* | redshiftseed 
*password* | redshift     

Create a database called `redshiftseed` and make the `redshiftseed` role the owner of this database. Edit the properties of the `public` schema in the newly created database to be also owned by `redshiftseed` role.

# Usage

Run the `Redshift.Seed` project and observe the console. You should see the migrations being applied. Once done navigate your browser to:

```
http://localhost:5000
```

You will see a simple `Hello World!` message.

Try the API by navigating to:

```
http://localhost:5000/v1/Thing
http://localhost:5000/v1/User
http://localhost:5000/v1/Usergroup
```

Try the various query parameters, such as:

```
http://localhost:5000/v1/User?limit=2&page=1&username=admin
```