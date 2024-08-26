# Notice
This wiki is under development, and currently you are unable to add the dependency to your project.

# Getting Started
First, add the dependency to your project with Maven or Gradle.

## Using Maven
```xml
<dependency>
  <groupId>io.github.justanoval</groupId>
  <artifactId>lockable</artifactId>
  <version>1.0.0+1.21</version>
</dependency> 
```

## Using Gradle
```gradle
dependencies {
    implementation 'io.github.justanoval:lockable:1.0.0+1.21'
}
```
# Custom Locks
To create a custom lock, register a `LockItem`. To do this, I recommend extending `AbstractLockItem`.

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
- Whether the player can use the key in hand or not (dependent on the lock).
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

## `LockItem#canUseKey`
`LockItem#canUseKey` is used externally and takes priority, and is good for setting what key(s) can be used on the lock, blacklist or whitelist.

Take a look at [WeatheredLockItem](https://github.com/justanoval/Lockable/tree/main/src/main/java/io/github/justanoval/lockable/items/lock/WeatheredLockItem) to understand when to use `LockItem#canUseKey` over `KeyItem#canUseKey`.

## Custom Renderers
It is currently not possible to make a custom renderer, but it is being worked on. 
[Track the issue here](https://github.com/justanoval/Lockable/issues/2).
# Custom Keys
To create a custom key, register a `KeyItem`. To do this, I recommend extending `AbstractKeyItem`.

Your class may look something like this:
```java
public class CustomKeyItem extends AbstractKeyItem {
	public CustomKeyItem(Settings settings) {
		super(settings);
	}

	@Override
	public boolean canUseKey(ItemStack itemStack, PlayerEntity player, LockableBlockEntity lockable) {
		// Only work if the key is on a chest
		return lockable.getBlockEntity() instanceof ChestBlockEntity;
	}
}
```
## `KeyItem#canUseKey`
`KeyItem#canUseKey` is used internally, meaning it's used in `tryUseKey`, and is good for key-dependent clauses.


Take a look at [NormalKeyItem](https://github.com/justanoval/Lockable/tree/main/src/main/java/io/github/justanoval/lockable/items/key/NormalKeyItem) to understand when to use `LockItem#canUseKey` over `KeyItem#canUseKey`. 

# Custom Lockable Block Entity
In most cases, all you need to do is make sure your entity extends `LockableContainerBlockEntity`. This is a Minecraft class. Certain blocks like the chest, barrel, furnace, dispenser, etc. all extend this class, and can thus be locked.

If your block is not a container, you should be able to implement `LockableBlockEntity` or extend `AbstractLockableBlockEntity` (recommended).

However, this portion is still in development and has not been tested. Locking blocks like doors, pistons, etc. may not work as expected.

# Helper Functions
The [Lockable](https://github.com/justanoval/Lockable/blob/main/src/main/java/io/github/justanoval/lockable/api/Lockable.java) class is the static API helper. Check out the JavaDocs to understand more about how to use them.