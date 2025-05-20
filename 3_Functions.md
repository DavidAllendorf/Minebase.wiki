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
TODO

# 

