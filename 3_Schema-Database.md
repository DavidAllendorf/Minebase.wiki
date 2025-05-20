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
The Schema has following Structure.<br>
You define all Tables in this JSON.<br>
On the first Initialisation the Schema is created.<br>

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