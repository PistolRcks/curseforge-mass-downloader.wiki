## The File Structure Explained
In all CurseForge modpack zip files, there is a file at the root called `manifest.json`. `curseforge-mass-downloader` uses this file to download mods. The file structure is as follows:

```
{
  "minecraft": {
    "version": `string`,
    "modLoaders": [
      {
        "id": `string`,
        "primary": `bool`
      }
      [ may include any number of modLoaders ]
    ]
  },
  "manifestType": `string`,
  "manifestVersion": `int`,
  "name": `string`,
  "version": `string`,
  "author": `string`,
  "projectID": `int`,
  "files": [
    {
      "projectID": `int`,
      "fileID": `int`,
      "required": `bool`
    }
    [ may include any number of files ]
}
```

* `minecraft - version`: The name of the Minecraft version. [e.g. `"1.12.2"`]
* `minecraft - modLoaders - id`: The id of the modLoader used in the modpack. [e.g. `"forge-14.23.5.2838"`]
* `minecraft - modLoaders - primary`: Unsure. Possibly the first modLoader to use, and other modLoaders are failsafes. In the script, the first primary modloader is the only one downloaded, and the rest are ignored.
* `manifestType`: Unsure. "minecraftModpack" may be the only manifestType for modpacks. Not used in the script. [e.g. `"minecraftModpack"`]
* `manifestVersion`: Unsure. Not used in the script. [e.g. `1`]
* `name`: Name of the modpack. Not used in the script. [e.g. `"FooBar Modpack"`]
* `version`: Version of the modpack. Not used in the script. [e.g. `"0.0.1"`]
* `author`: Name of the author of the modpack. Not used in the script. [e.g. `"Mr. Baz"`]
* `projectID`: Project ID of the modpack. Found on the right side of the modpack's page. Not used in the script. [e.g. `289267`]
* `files - projectID`: Project ID of a mod. Found of the right side of the mod's page. [e.g. `235279`]
* `files - fileID`: ID of the mod's specific version. Found in the address of the mod's specific version's page (i.e. `https://www.curseforge.com/minecraft/mc-mods/{modName}/files/{fileID}`). The script will automatically choose the latest version if this is not present. [e.g. 2518667]
* `files - required`: Denotes if the mod is required or not. Currently is ignored, and all mods will download.

## The Bottom Line
Essentially, the file can be cut down to this:
```
{
  "minecraft": {
    "version": `string`
  },
  "files": [
    {
      "projectID": `int`,
      "fileID": `int`,
      "required": `bool`
    }
    [ may include any number of files ]
}
```