# Database Seeding in Smoelenboek

This guide will walk you through what database seeding is and how to implement it in Smoelenboek.

## What is Seeding?
Database seeding is the process of populating a database with an initial set of data. This data can be used for testing purposes, to provide a set of default data, or to restore a database to a known state. Seeding can be especially useful during development to ensure a consistent environment or to simulate certain conditions by introducing specific data sets.

## Creating a Seed File

In Smoelenboek, seeding is implemented through seed files. Here's how to create one:

1. Create a new file in the appropriate directory with the naming convention NameSeeder.ts, where "Name" should represent the content or purpose of the seed (e.g., UserSeeder.ts for seeding user data).
2. Structure your seed file by creating a class. The class should look like the following:
```
xport default class UserSeeder implements Seeder {
  name = "UserSeeder";

  async run(database: DataSource) {
    process.exit();
  }

  async revert() {}
}
```
3. Save the file.

## Running the Seed
Once you've created your seed file, you can run it to populate the database with the data defined in the seed:
```bash
yarn workspace smoelenboek-backend run execute seed <filename>
```

**Note**: When specifying the <filename>, do not include the .ts extension. For instance, if you created a UserSeeder.ts file, you'd run:
```bash
yarn workspace smoelenboek-backend run execute seed UserSeeder
```