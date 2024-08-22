# Step 1: Adding the Maven/Gradle dependency

### Using Maven

Inside of your Maven repositories add the following:
```xml
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
```

Then, inside of your Maven dependencies add the following:
```xml
	<dependency>
	    <groupId>com.github.amnoah.sharkbyte-bossbar</groupId>
	    <artifactId>core</artifactId>
	    <version>1.0.0</version>
	    <scope>compile</scope>
	</dependency>
```

### Using Gradle

Inside of your Gradle repositories add the following:
```gradle
	maven { url 'https://jitpack.io' }
```

Then, inside of your Gradle dependencies add the following:
```gradle
	implementation 'com.github.amnoah.sharkbyte-bossbar:core:1.0.2'
```

# Step 2: Relocating the package

To prevent any potential package conflicts you should relocate the package. Provided are examples of how to do this in Maven and Gradle - keep in mind that the shaded pattern is just an example and should be changed to something unique to prevent conflicts with other projects.

### Using Maven

Using the Maven Shade Plugin, you should add the following to your relocations tab:
```xml
	<relocation>
	    <pattern>sharkbyte.bossbar</pattern>
	    <shadedPattern>my.name.plugin.shaded.bossbar</shadedPattern>
	</relocation>
```

### Using Gradle

Using shadowJar on Gradle, you should add the following relocation:
```gradle
	sharkbyte.bossbar-> my.name.plugin.shaded.bossbar
```

# Step 3: Reload your dependency system

Once reloaded, you should be able to use sharkbyte-bossbar!