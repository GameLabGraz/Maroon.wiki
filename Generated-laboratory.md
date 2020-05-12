***
## Creating a new experiment preview

Creating a prefab variant of the prefab `scenes/Laboratory/Prefabs/ExperimentPreview/preExperimentPreview` is the first step of building a new preview for an experiment. The prefab contains two game objects:

### EditorOnly
The contents of this game object help positioning the preview. A reference indicates how the player will be able to walk along the preview. A template consisting of floor and wall indicates how much space is available for placing items. Note that there might appear windows on the wall that are not placed in this preview. All of those elements will not be visible in the generated laboratory.

### ExperimentPreview
All elements of the preview should be children of this game object. An entry point to the experiment can be provided by placing the prefab `scenes/Laboratory/Prefabs/InfoSign/InfoSign` and linking the corresponding scenes in the attached script.

***
## Adding an experiment preview to the laboratory

There is a script attached to the game object `SegmentBuilder` in the prefab `scenes/Laboratory/Prefabs/preLaboratory` that places experiment previews in the laboratory. The previews to be displayed can be dragged into the array `Prefabs Experiment Preview`.

***