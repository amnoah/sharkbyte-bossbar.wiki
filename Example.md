### Creating example

This code will create a new boss bar for the user that has the text "Example BossBar", full health, and is the color green.

```java
private BossBar bossBar;

public void createBossBar(User user) {
    bossBar = BossBar.createBossBar(user, "Example BossBar", 1.0, WrapperPlayServerBossBar.Color.GREEN, null);
    bossBar.create();
}
```

### Updating text example

This code will update the text on the boss bar with the inputted string.

```java
public void updateText(String text) {
    bossBar.setText(text);
    bossBar.update();
}
```

### Updating settings

This code will set the boss bar to be 75% full, be the color white, and be divided into 20 segments.

```java
public void updateSettings() {
    bossBar.setHealth(0.75);
    bossBar.setColor(WrapperPlayServerBossBar.Color.WHITE);
    bossBar.setDivision(WrapperPlayServerBossBar.Division.NOTCHES_20);
    bossBar.update();
}
```

### Destroying example

This code will destroy the boss bar from the client's registry.

```java
public void destroyBossBar() {
    bossBar.destroy();
}
```