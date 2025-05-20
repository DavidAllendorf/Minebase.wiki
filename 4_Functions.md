# Initialisation
Initialisation in a Minecraft Plugin
```java
    private final MineDb api;

    @Override
    public void onEnable() {
        this.getServer().getPluginManager().registerEvents(this, this);
        try {
            this.api = new MineDb(getLogger(), getDataFolder());
            doSomething(this.api); //Example
        } catch (Exception e) {
            log.severe("Database couldn't be initialized");
        }
    }

    @Override
    public void onDisable() {
       this.api.close();
    }

```
# Special Initialisation

# Insert
```java
   InsertRow row = new InsertRow();
   row.put("uuid", "1");
   row.put("name", "Test_1");
   row.put("progress", "10");
   ReturnSet returnValSimple = api.insert(TEST_TABLE,row);
   //returnValSimple.getChangedRows();
```

# Insert Multi
```java
   InsertMultiRows multiRows = new InsertMultiRows();
   InsertRow row1 = new InsertRow();
   row1.put("uuid", "2");
   row1.put("name", "Test_2");
   row1.put("progress", "20");
   multiRows.add(row1);

   InsertRow row2 = new InsertRow();
   row2.put("uuid", "3");
   row2.put("name", "Test_3");
   row2.put("progress", "30");
   multiRows.add(row2);

   ReturnSet returnVal = api.insert(TEST_TABLE,multiRows);
   //returnVal.getChangedRows();
```

# Update
```java
   UpdateRow updateData = new UpdateRow();
   updateData.put("uuid", "33");
   updateData.put("name", "Test_3_Updated");
   updateData.put("progress", "30.3");
   ReturnSet returnVal = api.update(TEST_TABLE, updateData, cond("uuid = 3"));
   //returnVal.getChangedRows()
```

# Delete
```java
   ReturnSet returnVal = api.delete(TEST_TABLE, cond("uuid = 2"));
   //returnVal.getChangedRows();
```

# Select
```java
   ReturnSet rs =  api.select(TEST_TABLE, col("uuid","name", "progress"), cond("uuid > 3"), sort("uuid desc"));
   //rs.getColumn(0,"uuid");
   //rs.getColumn(1,"name")
```

# More to Come....

