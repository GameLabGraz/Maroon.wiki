***
## Global Entities
Global entities are prefabs accompanied by scripts that are loaded in every scene. All global entities should be singletons, so that there can only be one instance of them. Global entities are also not re-loaded on every scene load. If loaded once, they stay active until Maroon gets closed.

### GlobalEntityLoader
The `GlobalEntities` prefab has to be placed in every scene that should automatically load all global entities. The `GlobalEntityLoader` is responsible for instantiating the global entities.

### BootstrappingManager
The BootstrappingManager is responsible for setting up Maroon. It handles initial tasks such as detecting the VR state, checking the URL parameters in the WebGL build or loading the first scene after the bootstrapping scene.

### SceneManager
The SceneManager (in conjunction with the CustomSceneAsset, SceneCategory and SceneType) is responsible for handling tasks related to scenes in Maroon, including finding scene categories, scene assets, loading scenes, and keeping track of previously loaded scenes. In the prefab of the SceneManager the scenes are assigned to scene categories. The laboratories are generated according to these scene categories.

### LanguageManager

### SoundManager

### WebGLURlParameterReader

***
If your script/shader visualizes or interacts with a 3d object it should not depend on the positioning and rotation of the object, it should work if the object is re-positioned and rotated.

[Microsoft C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)\
https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/
https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions

***

For scripts we use UNIX style line endings (LF terminated) NOTE: Maybe not? The unity standard seems to have changed here since v2019

***