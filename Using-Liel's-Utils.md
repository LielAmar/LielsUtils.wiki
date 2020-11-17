## Adding Liel's Utils to your project
To add Liel's Utils to your project, you need to add it to your maven dependencies as such:
```xml
<!-- LielsUtils -->
    <repository>
        <id>lielamar-api</id>
        <url>https://api.lielamar.com/repository/maven-public/</url>
    </repository>
...
    <dependency>
        <groupId>com.lielamar</groupId>
        <artifactId>LielsUtils</artifactId>
        <version>1.1.9</version>
        <scope>compile</scope>
    </dependency>
```

## Creating a scoreboard
```java
    @EventHandler
    public void onLogin(PlayerLoginEvent e) {
        main.getScoreboardManager().injectPlayer(e.getPlayer());
        List<String> rawLines = main.getConfig().getStringList("scoreboardLines");
        ScoreboardManager.Line[] lines = (ScoreboardUtils.assembleScoreboard(rawLines, new Pair<>("%date%", TextUtils.getDate()),
                                new Pair<>("%map%", "Map"),
                                new Pair<>("%players%", Bukkit.getOnlinePlayers().size() + ""));
        main.getScoreboardManager().getScoreboard(e.getPlayer()).updateLines(lines);
    }
```

## Creating a bossbar
```java
class CustomPlayer {
    private BossBar bossBar;

    public void updateBossBar(String message) {
        if(bossBar == null)
            this.bossBar = new BossBar(message, player.getLocation());
        else
            this.bossBar.update(message, player.getLocation());

        this.bossBar.display(player);
    }
}
```

## Using validation
```java
    public void validate(Validation...  validations) throws Exception {
        List<Validation> violations = Validation.validateParameters(validations);

        if(violations.size() > 0) {
            // Couldn't valid all validations
            for(Validation violation : violations)
                throw new Exception("Exception: " + violation.getMessage());
        }
    }
```

## Using the map manager
```java
    @Override
    public void onEnable() {
        this.mapManager = new MapManager(this).saveAllMaps();
    }

    @Override
    public void onDisable() {
        this.mapManager.restoreAllMaps();
    }
```

## Using the file manager
```java
    @Override
    public void onEnable() {
        this.fileManager = new FileManager(this);
        List<String> messages = this.fileManager.getConfig("messages.yml").getConfig().getStringList("messages");
    }
```