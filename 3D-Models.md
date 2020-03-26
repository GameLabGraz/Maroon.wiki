***

## Scaling

Unity works in arbitrary units. The default physics work on the assumption that one unit is one meter/kilogram. The VR-setup also assumes that one unit is one meter. Therefore all models should be designed in such a way that one unit is equal to one meter.

***

## Importing

In order to prevent import issues during version upgrades all models should be included via FBX. Blender and other 3d-model files should not be placed inside the unity folder.

Additionally, all 3d-models should be created in life size to prevent scaling issues in VR. That means that if a model is exported to FBX with a scaling factor of 1, imported into unity with a scaling factor of 1 and placed in a scene with a scaling factor of 1, the model has the correct size for a VR-Player with a scaling factor of 1.

***