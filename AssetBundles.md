Using AssetBundles
---

For examples, see the [xLuaFramework](https://github.com/chaolunner/xLuaFramework) GitHub respository.

Basic Setup
---

A basic assetbundle assets directory structure looks like this:

[[https://github.com/chaolunner/UnityFramework/wiki/images/assetbundle-assets-directory-structure.png]]

You can create **AB_Resources** folder any where under the **Assets** folder, but you need to know AB_Resources is a special directory also like **Plugins**, **Resources**, **StreamingAssets**.

The first level directory below AB_Resources is divided by your project scenes, which means that all assets in this directory are related to the corresponding scene.

But partitioning by scenes is just a concept. It doesn't mean that how many scenes you have in your project need to create how many corresponding directories, and you also can create a shared directory for assets shared by multiple scenes.

The second level directory below AB_Resources is divided by the type or function of the assets.

The thrid level directory below AB_Resources can contain related assets or more subdivided directories, but it is important to note that all assets names in the thrid level directory can't repeat, even if they are in different directories.

How to Build AssetBundles
---

[[https://github.com/chaolunner/UnityFramework/wiki/images/assetbundles-utilities.png]]

- Select Tools > AssetBundles > Set Labels

  Set the assetbundle name and variant for assets in the AB_Resources.

- Select Tools > AssetBundles > Build AssetBundles

  Export assetbundles to StreamingAssets folder, the assetbundle platform depend on you current platform.

- Select Tools > AssetBundles > Delete All

  Delete all assetbundles related to the current platform under the StreamingAssets folder. (It is very useful when you want do a clean build)

- Select Tools > AssetBundles > Clear Cache

  Removes all AssetBundle content that has been cached by the current application. (It is very useful when you test in the Editor)

How to run http server in the Editor
---

Enable Edit > Preferences... > Http Server > Is Enable

[[https://github.com/chaolunner/UnityFramework/wiki/images/http-server.png]]

The http server will auto running when you play in the editor after you enabled server.

Note that when you want to use other devices to access your http server, remember to change `localhost` to your host's real ip address. (cmd > ipconfig > Ethernet adapter Ethernet: IPv4 Address. . . . . . . . . . . : )

Scripting API
---

- **ABLoader**

  Methods | Description | Parameters
  -|-|-
  IEnumerator LoadAssetBundle() | Load single assetbundle.
  Object LoadAsset(string assetName, bool isCache) | Loads asset with name from the bundle. | assetName: You should specify exactly the name that was in AssetBundleBuild object, that is the object's relative path with the file extension. <br> isCache: Load asset from asset bundles or cache, if you need to load this asset frequently, we recommended that you enable it. </br>
  void UnloadAsset(Object asset) | The referenced asset (assetToUnload) will be unloaded from memory. The object will become invalid and can't be loaded back from disk. Any subsequently loaded Scenes or assets that reference the asset on disk will cause a new instance of the object to be loaded from disk. This new instance will not be connected to the previously unloaded object. |
  void DisposeUnused() | Compressed file data for assets inside the bundle will be unloaded, but any actual objects already loaded from this bundle will be kept intact. Of course you won't be able to load any more objects from this bundle. |
  void Dispose() | All objects that were loaded from this bundle will be destroyed as well. If there are game objects in your Scene referencing those assets, the references to them will become missing. |
  string[] GetAllAssetNames() | Return all asset names in the AssetBundle, otherwise empty string array is returned. |

- **ABManifestLoader**

  Methods | Description | Parameters
  -|-|-
  IEnumerator LoadMainifestFile() | Load the mainifest file. AssetBundleManager will call this function when Awake(). |
  AssetBundleManifest GetABManifest() | Get the mainifest. Note that the mainifest load is completed before getting it. |
  string[] GetAllDependencies(string abName) | Get all the dependent AssetBundles for the given AssetBundle. | abName: Name of the asset bundle.
  void Dispose() | All objects that were loaded from this mainifest will be destroyed as well. |
  bool HasAssetBundle(string abName) | Check if an AssetBundle contains a specific object. | Returns true if an object referred to by name is contained in the AssetBundle, false otherwise.

- **MultiABLoader**

  Methods | Description | Parameters
  -|-|-
  IEnumerator LoadAssetBundle(string abName) | Loads assetbundle with name and the asset bundles it depends on. | abName: Name of the asset bundle.
  Object LoadAsset(string abName, string assetName, bool isCache) | Loads asset with name from the bundle. | abName: Name of the asset bundle. <br> assetName: You should specify exactly the name that was in AssetBundleBuild object, that is the object's relative path with the file extension. </br> <br> isCache: Load asset from asset bundles or cache, if you need to load this asset frequently, we recommended that you enable it. </br>
  void Dispose() | All objects that were loaded from these bundles will be destroyed as well. If there are game objects in your Scene referencing those assets, the references to them will become missing. |

- **ABLoaderManager**

  Methods | Description | Parameters
  -|-|-
  static ABLoader Create(string abName, Hash128 abHash = new Hash128()) | New ABLoader() and make sure it will not repeat. | abName: Name of the asset bundle. <br> abHash: the hash for the asset bundle. </br>
  static float GetContentSize(int unit = 1) | Returns the total size of the body data from the remote server. | unit: Return unit size, 0 = byte, 1 = KB, 2 = MB, 3 = GB, ...
  static float GetDownloadedSize(int unit = 1) | Returns the size of body data the system has downloaded from the remote server. | unit: Return unit size, 0 = byte, 1 = KB, 2 = MB, 3 = GB, ...
  static float GetDownloadProgress() | Returns a floating-point value between 0.0 and 1.0, indicating the progress of downloading body data from the server. |
  static int GetDownloadIntProgress() | Returns a int-point value between 0 and 100, indicating the progress of downloading body data from the server. |
  static void Dispose(string abName) | All objects that were loaded from this bundle will be destroyed as well. If there are game objects in your Scene referencing those assets, the references to them will become missing. | abName: Name of the asset bundle.

- **AssetBundleManager**

  Methods | Description | Parameters
  -|-|-
  IEnumerator DownloadAssetBundle() | Downloaded asset bundles from the remote server. |
  IEnumerator LoadAssetBundle(string sceneName, string abName, ABLoadCompleted onLoadCompleted = null) | Load asset bundle with name. | sceneName: AB_Resources first level directory name. <br> abName: Name of the asset bundle. </br> <br> onLoadCompleted: Delegate when load completed. </br>
  Object LoadAsset(string sceneName, string abName, string assetName, bool isCache) | Loads asset with name from the bundle. | sceneName: AB_Resources first level directory name. <br> abName: Name of the asset bundle. </br> <br> assetName: You should specify exactly the name that was in AssetBundleBuild object, that is the object's relative path with the file extension. </br> <br> isCache: Load asset from asset bundles or cache, if you need to load this asset frequently, we recommended that you enable it. </br>
  void Dispose(string sceneName) | All objects that were loaded from this directory's bundle will be destroyed as well. If there are game objects in your Scene referencing those assets, the references to them will become missing. | sceneName: AB_Resources first level directory name.
  void DisposeUnloaded(params string[] excludeScenes) | Compressed file data for assets inside the bundle will be unloaded, but any actual objects already loaded from this bundle will be kept intact. Of course you won't be able to load any more objects from this bundle. | excludeScenes: Exclude bundle in these directories.

- **AssetBundleInstaller**

  AssetBundleInstaller will work automatically when you put its prefab in the `Resources/Installers/` directory.

  - Will auto pre-download asset bundles from remote server when app running.

  - Will auto unload unused asset bundles when scene load.
