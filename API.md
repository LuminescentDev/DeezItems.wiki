# Getting Started

Replace $VERSION$ with the version of the plugin you are using.

### Gradle:
```gradle
repositories {
    maven { 
        url = 'https://repo.luminescent.dev/repository/public/' 
    }
}

dependencies {
    implementation 'dev.luminescent:deezitems:$VERSION$'
}
```

### Maven:
```xml
<repositories>
    <repository>
        <id>luminescent-repo</id>
        <url>https://repo.luminescent.dev/repository/public/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>dev.luminescent</groupId>
        <artifactId>DeezItems</artifactId>
        <version>$VERSION$</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

# template repository

If you would like an example repository you can clone and build off of you are free to use [this template](https://github.com/AkiraDevelopment/DeezItems-Addon-Template). The template will always be updated to the latest version and example item will be updated with all the newest features

# Creating an item

Example items can be found [here](https://github.com/AkiraDevelopment/DeezItems/tree/main/src/main/java/xyz/akiradev/deezitems/defaultitems)

# Registering items and rarity's

To register an item/Rarity
```java
import org.bukkit.plugin.java.JavaPlugin;
import xyz.akiradev.deezitems.DeezItems;
import xyz.akiradev.deezitems.utils.ItemRarity;
import your.groupid.deezitemsexampleaddon.items.ExampleItem;

public final class DeezItemsAddonTemplate extends JavaPlugin {

    @Override
    public void onEnable() {
        // Plugin startup logic
        registerItems();
        registerCustomRaritys();
    }

    @Override
    public void onDisable() {
        // Plugin shutdown logic
    }

    public void registerItems(){
        // Register items here
        DeezItems.registerItem("example_item", new ExampleItem());
    }

    public void registerCustomRaritys(){
        // Register custom raritys here
        ItemRarity.Raritys.put("Example_Rarity", "#0017ff");
    }

}
```

# Depend

You will need to add depend: [ DeezItems ] in your plugin.yml due to addons requiring the main plugin to function.



