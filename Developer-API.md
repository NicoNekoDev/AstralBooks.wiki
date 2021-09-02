## Working with filters
The plugin was created to save custom books and allow other plugins to get/put/edit/delete them.

```java
public class MainClass extends JavaPlugin {
    private CitizensBooksAPI api;

    @Override
    public void onEnable() {
        this.api = ((CitizensBooksPlugin) Bukkit.getPluginManager().getPlugin("CitizensBooks")).getAPI();
    }

    public void sendFilterToPlayer(Player player, String filter_name) {
        if (this.api == null) { // make sure that the api was found
            System.out.println("Couldn't find the CitizensBooks API!");
        } else {
            if (this.api.hasFilter(filter_name)) { // check if filter exists
                ItemStack book = this.api.getFilter(filter_name);
                this.api.openBook(player, book); // open the book (filter) for the player
            } else {
                System.out.println("Couldn't find the filter!");
            }
        }
    }
}
```

## Working with events
For now CitizensBooks only have one event `BookNPCClickEvent`

```java
private CitizensBooksAPI api;

@EventHandler
public void event(BookNPCClickEvent event) {
    System.out.println("The player named " + event.getPlayer().getName() + " clicked the NPC with ID " + event.getNPC().getId());
    event.setBook(this.api.getFilter("the_book", new ItemStack(Material.WRITTEN_BOOK)));
}
```