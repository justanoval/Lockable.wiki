This page is WORK IN PROGRESS.

# Getting Started
This is where my Maven stuff will go.
# Custom Locks
To create a custom lock, simply register a `LockItem`. To do this, I recommend extending `AbstractLockItem`.

The only required function in an `AbstractLockItem` is `getEntityTexturePath`, which is just an `Identifier` pointing to the location of the texture you want to use for the lock. So, your lock class may look [something like this](https://github.com/justanoval/Lockable/blob/main/src/main/java/io/github/justanoval/lockable/items/lock/ScrapLockItem.java):
```java
public class CustomLockItem extends AbstractLockItem {
	public CustomLockItem(Settings settings) {
		super(settings);
	}

	@Override
	public Identifier getEntityTexturePath() {
		return Identifier.of("mymod", "textures/entity/custom_lock.png");
	}
}
```

With this new class, we can customize some functionality:
- What happens when you try to place the lock on a lockable block entity.
- Whether the player can use the key in hand or not.
- What happens after you lock the lock.
- What happens after you unlock the lock.
- Every sound event the lock emits.

Check out JavaDocs on [AbstractLockItem](https://github.com/justanoval/Lockable/blob/main/src/main/java/io/github/justanoval/lockable/api/lock/AbstractLockItem.java) for more information on customizing functionality.

From there, just [register the item](https://github.com/justanoval/Lockable/blob/main/src/main/java/io/github/justanoval/lockable/items/LockableItems.java), and it should work:
```java
public final class MyModItems {
	public static final Item CUSTOM_LOCK = new CustomLockItem(new Item.Settings()
		.maxCount(1)
	);

	public static void register() {
		Registry.register(Registries.ITEM, Identifier.of("mymod", "custom_lock"), CUSTOM_LOCK);
	}
}
```
Learn more about registering items [here](https://wiki.quiltmc.org/en/items/first-item).
## Custom Renderers
It is currently not possible to make a custom renderer, but it is being worked on. 
[Track the issue here](https://github.com/justanoval/Lockable/issues/2).
# Custom Keys
# Custom Lockable Block Entity