An experiment config for some supported experiments can be stored as a JSON string. You can create your own JSON experiment configurations e.g. [to send them to be loaded in a WebGL build of Maroon](./Integrating-Maroon's-WebGL-Build-Into-Your-Website).

The configurations for different experiments might differ from each other significantly. Each JSON config should start with the appropriate `$type` field to allow Unity to parse the JSON correctly, e.g. 
```
"$type": "Maroon.Physics.Optics.Manager.OpticsParameters, Maroon.Experiments.OpticsSimulations, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null",
```
Below you can find documentation on how to assemble a JSON config string yourself and where to find examples.

***
### 3D Motion Simulation
The 3D Motion Simulation experiment configuration allows you to choose one of the predefined backgrounds, change the functions, DeltaT, etc.

**Example:**
```
{
	"$type": "Maroon.Physics.ThreeDimensionalMotion.ThreeDimensionalMotionParameters, Maroon.Experiments.3DMotionSimulation, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null",
	"Background" : "ExperimentRoom",
	"Particle" : "Particle",
	"FX" : "-x",
	"FY" : "0",
	"FZ" : "0",
	"M" : "1",
	"T0" : "0",
	"DeltaT" : "0.05",
	"Steps" : "500",
	"X" : "0",
	"Y" : "0",
	"Z" : "0",
	"Vx" : "1",
	"Vy" : "0",
	"Vz" : "0"
}
```
Examples for the 3D Motion Simulation configurations can be found here: [https://github.com/GameLabGraz/Maroon/tree/develop/unity/Assets/StreamingAssets/Config/3DMotionSimulation](https://github.com/GameLabGraz/Maroon/tree/develop/unity/Assets/StreamingAssets/Config/3DMotionSimulation).

***
### Optics 