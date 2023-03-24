### Working with filters
The plugin was created to save custom books and allow other plugins to get/put/edit/delete them.

```java
public class MainClass extends JavaPlugin {
    private AstralBooksAPI api;

    @Override
    public void onEnable() {
        this.api = ((AstralBooksPlugin) Bukkit.getPluginManager().getPlugin("AstralBooks")).getAPI();
    }

    public void sendFilterToPlayer(Player player, String filterName) {
        if (this.api == null) { // make sure that the api was found
            System.out.println("Couldn't find the AstralBooks API!");
        } else {
            if (this.api.hasFilterBook(filter_name)) { // check if filter exists
                ItemStack book = this.api.getFilterBook(filter_name);
                this.api.openBook(player, book); // open the book (filter) for the player
            } else {
                System.out.println("Couldn't find the filter!");
            }
        }
    }
}
```

### Working with events
For now AstralBooks only have one event `BookNPCClickEvent`

```java
private AstralBooksAPI api;

@EventHandler
public void event(BookNPCClickEvent event) {
    System.out.println("The player named " + event.getPlayer().getName() + " clicked the NPC with ID " + event.getNPC().getId());
    event.setBook(this.api.getFilterBook("the_book", new ItemStack(Material.WRITTEN_BOOK)));
}
```