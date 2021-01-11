***
## Global Entities
Global entities are prefabs accompanied by scripts that are loaded in every scene. All global entities should be singletons, so that there can only be one instance of them. Global entities are also not re-loaded on every scene load. If loaded once, they stay active until Maroon gets closed.

### GlobalEntityLoader
The `GlobalEntities` prefab has to be placed in every scene that should automatically load all global entities. The `GlobalEntityLoader` is responsible for instantiating the global entities.

### BootstrappingManager
The BootstrappingManager is responsible for setting up Maroon. It handles initial tasks such as detecting the VR state, checking the URL parameters in the WebGL build or loading the first scene after the bootstrapping scene.

### SceneManager
The SceneManager (in conjunction with the CustomSceneAsset, SceneCategory and SceneType) is responsible for handling tasks related to scenes in Maroon, including finding scene categories, scene assets, loading scenes, and keeping track of previously loaded scenes. In the prefab of the SceneManager the scenes are assigned to scene categories. The laboratories are generated according to these scene categories.

Note: The CustomSceneAsset was created because the Unity scene asset is only available in the editor, so it is not usable in the player. The CustomSceneAsset is just a PropertyDrawer. That means that the equal operator will not work. Compare the name or path property of the CustomSceneAsset instead!

### GameManager
The GameManager should be responsible for basic global game states. Unfortunately it is a conglomerate of things that should either be moved to one of the other managers or deleted because it is not in use anymore.

### LanguageManager
The LanguageManager is responsible for the localization of Maroon. It is **not** a global entity yet and has to be converted.

### SoundManager
The SoundManager is responsible for audio settings, common sound effects and common music in Maroon.

### NetworkManager
The NetworkManager is responsible for the networking (multiplayer, communication with the list server and other players) in Maroon. It is **not** a global entity that is loaded automatically yet and has to be converted.

### WebGLUrlParameterReader
The WebGLUrlParameterReader is responsible for reading the parameters of the URL in the WebGL build. It is not a typical global entity, as it is implemented as a JavaScript plugin and a static function to communicate with the JS plugin.

***

If your script/shader visualizes or interacts with a 3d object it should not depend on the positioning and rotation of the object, it should work if the object is re-positioned and rotated.



https://github.com/dotnet/runtime/blob/master/docs/coding-guidelines/coding-style.md

https://google.github.io/styleguide/csharp-style.html

[Microsoft C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)\
https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/
https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions

***

For scripts we use UNIX style line endings (LF terminated) NOTE: Maybe not? The unity standard seems to have changed here since v2019

***