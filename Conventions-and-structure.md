***

This is a work in progress. More info will be added as soon as new conventions are established.

***

# 3d-model files

In order to prevent import issues during version upgrades all models should be included via FBX. Blender and other 3d-model files should not be placed inside the unity folder.

Additionally, all 3d-models should be created in life size to prevent scaling issues in VR. That means that if a model is exported to FBX with a scaling factor of 1, imported into unity with a scaling factor of 1 and placed in a scene with a scaling factor of 1, the model has the correct size for a VR-Player with a scaling factor of 1.

***

# Folder structure
The following structure is found in the root folder of this repository. Note: This is the intended folder structure, the project does not follow this structure consistently yet.

* `blender/` (maybe rename to `3d-models/`)
  * `3d-model-1/`
    * Contains blender files for this 3d-model and other related files
  * `3d-model-2/`
  * ...

* `gimp/` (maybe rename to `textures/` or `images/` or merge with `images/` folder)
  * Contains project files of image editing software (gimp, photoshop, etc.)
  * Exports from these project files are included in the unity project

* `images/`
  * Contains screenshots of the project, logos, icons, images used in the readme and similar files

* `unity/`
  * Contains the unity project
  * `Assets/`
    * `0Refactored/` (rename to `Maroon/`)
      * Contains all relevant assets for Maroon (all files that are not part of a plugin or imported external assets)
      * `reusableBase/`
        * Contains reusable/global base assets such as the player or the camera
      * `reusableFonts/`
        * Contains fonts
      * `reusableGui/`
        * Contains reusable user interface elements
      * `reusableImages/`
        * Contains central images such as logos or icons
      * `reusableMaterials/`
        * Contains materials that occur often in the project (such as materials for walls and floors)
      * `reusablePrefabs/` (maybe split this to reusableModels, reusableVisualizations etc.)
        * `prefab-1/`
          * Contains reusable prefabs and all related assets (materials, scripts, etc.) only used for this prefab
        * `prefab-2/`
        * ...
      * `scenes/` (rename to `rooms/` maybe?)
        * `laboratory/`
        * `menu/`
        * `experiments/`
          * `experiment-1/`
            * Contains all assets (prefabs, scripts, materials, scenes, etc.) that are only used for this room
          * `experiment-2/`
          * ...
    * `0Unused`
      * Contains all assets that are imported to but not used in the project. These files should either be refactored to be usable again or deleted from the project.
    * `WebGLTemplates/`
      * Contains WebGL-Export templates
      * `MaroonWeb/`
        * Contains the Maroon WebGL-template

***

# Naming conventions
TBA

***