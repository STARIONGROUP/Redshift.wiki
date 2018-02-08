The solution comes with a simple project that aims to demonstrate a simple practical example of Redshift in practice.

# Preparation

Create a PostgreSQL login role with the following credentials

*username*: redshiftseed
*password*: redshift

Create a database called `redshiftseed` and make the `redshiftseed` role the owner of this database. Edit the properties of the `public` schema in the newly created database to be also owned by `redshiftseed` role.