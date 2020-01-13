# Asset manager

As all mods are loaded to singe classloader, then it means that resources cannot have same name. To "workaround" that issue, an asset manager was created to make things prettier.

## Adding assets to own mod
You must add assets to `/assets/<your mod id>/` in jar, e.g `resources` directory in your IDE should look like this:

![](https://i.imgur.com/Pm2m51v.png)

Then you can access it using injected [AssetManager](https://github.com/OrionMinecraft/Orion/blob/master/OrionAPI/src/main/java/eu/mikroskeem/orion/api/asset/AssetManager.java) instance.

## Using asset manager
In mod class:

```java
@Inject
private AssetManager assetManager;

@Inject
@Named("configurationPath")
private Path configurationPath;

assetManager.copyAsset(configurationPath, "config.cfg");
```

To get other mods' assets:

```java
@Inject
private Orion orion;

ModInfo fooMod = orion.getMod("foo");
AssetManager fooAssetManager = orion.getAssetManager().forMod(fooMod);

InputStream configStream;
if ((configStream = fooAssetManager.getAsset("config.cfg")) == null) {
    throw new IllegalStateException("Could not get asset 'config.cfg' from mod 'foo'!");
}
```