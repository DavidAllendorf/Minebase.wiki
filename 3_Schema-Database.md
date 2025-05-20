You can choose on the Initialisation the Path and Name for the Schema and the Database.<br>
The Defaults are `data.db` and `schema_default.json`

If you use Minecraft and use the pluginPath() the Schema and Database are under:<br>
`server/plugins/YOUR_PLUGIN/...`<br>
`-data.db`<br>
`-schema_default.json`<br>

# Database
You don't need to install any drivers or programms for the SQLite Database to work.<br>
On the first Initialisation the Database is created.<br>


# Schema
The schema has following Structure.<br>
You define all Tables in this JSON.<br>
On the first Initialisation the Schema is created.<br>

The schema can be modified after creation. New columns or primary Keys are automatically added to existing tables without manual intervention. Before making any changes, it's recommended to back up the SQLite database by copying it manually. This ensures that you have a backup in case anything goes wrong during the migration.

```json
{
  "test_table": {
    "table": "test_table",
    "primary_keys": [
      "uuid",
      "name"
    ],
    "columns": [
      {
        "name": "uuid",
        "type": "INTEGER"
      },
      {
        "name": "name",
        "type": "TEXT"
      },
      {
        "name": "progress",
        "type": "REAL"
      }
    ]
  }
}

```