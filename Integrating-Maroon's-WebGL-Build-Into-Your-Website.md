You can create a link that directly loads a certain experiment or directly loads a specific experiment configuration.

Please follow the instructions under [Build Instructions](./build-instructions) to find out how you can get a WebGL build of Maroon. Once you have a build, upload it to your server. Maroon also has a few features that can help you integrate it into your website. Alternatively you can also use some (not all though) of the features with our web build hosted at [https://maroon.tugraz.at/build/web/](https://maroon.tugraz.at/build/web/).

# Overview
The following table provides an overview regarding which features are available and their requirements. 
> :warning: Please note that the experiment configuration loading is not supported for all experiments:

| Feature                             | Works with the <br> [TU Graz Web Build](https://maroon.tugraz.at/build/web/) | Works When Hosting <br> the Web Build Yourself |
| ----------------------------------- | ---------------------------------------------------------------------------- | ---------------|
| Linking to experiments              | :white_check_mark: | :white_check_mark: |
| Experiment Config via File (Preset) | :white_check_mark: | :white_check_mark: |
| Experiment Config via File (Custom) | :no_entry:         | :white_check_mark: |
| Experiment Config via Javascript    | :no_entry:         | :white_check_mark: |
| Experiment Config via URL Fragment  | :white_check_mark: | :white_check_mark: |

***
# Linking to Experiments

Linking to a specific experiment will automatically start the experiment once Maroon has loaded. For example, [this link](https://maroon.tugraz.at/build/web/?loadScene=FaradaysLaw) automatically loads the Faraday's Law experiment.

To load a specific experiment, simply append the following text to the URL where Maroon is hosted:
```
?loadScene=ExperimentName
```
For example, if Maroon is hosted on `https://maroon.tugraz.at/build/web/`, and you want to load the Pendulum experiment, the URL becomes 
`https://maroon.tugraz.at/build/web/?loadScene=Pendulum`.

***
# Load Experiment Configurations

Some experiments support loading a certain configuration for them from a source outside of the Maroon instance. The configurations are stored as a [JSON string](./experiment-config-json). Once you assembled a valid JSON string, you can then pass it to Maroon either via a file that lies on your web server, via Javascript, or via the URL fragment.

> :warning: Please note that config loading support for an experiment via one method does not automatically imply the config loading support via other methods.

The following table shows which experiments support loading their configuration with different methods.

| Experiment           | Via Config Files   | Via Javascript & <br/> URL Fragment |
| -------------------- | ------------------ | ----------------------------------- |
| 3D Motion Simulation | :white_check_mark: | :no_entry:                          |
| Optics               | :no_entry:         | :white_check_mark:                  |

***
## Load Experiment Configurations via Config Files Stored on your Webserver
An experiment configuration can be loaded by putting a file on your server where Maroon is hosted. When passing the desired config file as a URL Parameter, the server will then load the desired preset. Loading one of the default presets can also be done with our Maroon web build, e.g. [https://maroon.tugraz.at/build/web/?loadScene=3DMotionSimulation&config=BallInTheWind](https://maroon.tugraz.at/build/web/?loadScene=3DMotionSimulation&config=BallInTheWind). For custom presets, you need to create a JSON file on your server (see below).

**Supported Experiments:**
* 3D Motion Simulation

To load an experiment config, the JSON config needs to be present as a file on your server. The configs are located at `<Maroon Location>\StreamingAssets\Config\<Experiment>`, e.g. `<Maroon Location>\StreamingAssets\Config\3DMotionSimulation`. The filename (without the .json extension) will be the name of the config in-game. Please refer to [the Experiment Config JSON documentation](./experiment-config-json) to find out how to create a valid experiment config JSON.

To load the experiment config, you need to [link to the experiment scene as described above](./Integrating-Maroon's-WebGL-Build-Into-Your-Website#linking-to-experiments), and then append to the URL 
```
&config=configName
```
For example, if Maroon is hosted on `https://maroon.tugraz.at/build/web/`, to load the 3DMotionSimulation configuration RocketLaunch, the url would be `https://maroon.tugraz.at/build/web/?loadScene=3DMotionSimulation&config=RocketLaunch`.
> :information_source: Note that custom experiment configurations will also be selectable from the parameter preset dropdown in the experiment.

***
## Load Experiment Configurations via Javascript
An experiment config can be loaded dynamically by Maroon when the website that embeds Maroon sends a [JSON string](./experiment-config-json) via Javascript to the Maroon instance.

**Supported Experiments:**
* Optics

***
## Load Experiment Configurations via URL fragments
Similar to the [loading of experiment configurations via Javascript](./Integrating-Maroon's-WebGL-Build-Into-Your-Website#load-experiment-configurations-via-javascript), a config can also be loaded via a [JSON string](./experiment-config-json) passed in the URL fragment (i.e. the part of an URL after the `#`). To be more specific, the default HTML template of a Maroon build actually has Javascript code built-in that parses the URL fragment and then sends the JSON from the URL fragment to Maroon, as described above.

**Supported Experiments:**
* Optics

To create such a experiment config fragment URL, you have [link to the desired experiment scene as described above](./Integrating-Maroon's-WebGL-Build-Into-Your-Website#linking-to-experiments), and then append to the end of the URL:
```
#config=<jsonConfig>
```
So the full URL might look something like `https://maroon.tugraz.at/build/web/?loadScene=Optics#config=<replace with config JSON string>`.

> :warning: Beware that the JSON config string needs to be properly escaped! Browsers assume a `+` is a ` ` (space), thus you need to replace any actual `+` with `%2B` so that it works with browsers.

Naturally, as an experiment config might become quite long, the resulting URL can also be quite long. An example for a valid experiment config in the URL fragment is this link:
[https://maroon.tugraz.at/build/web/?LoadScene=Optics#config={%20%22$type%22:%20%22Maroon.Physics.Optics.Manager.OpticsParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22presetNameTranslationKey%22:%20%22Magnifying%20Glass%22,%20%22rayThickness%22:%200.15,%20%22cameraSettingBaseView%22:%20{%20%22$type%22:%20%22Maroon.Physics.Optics.Camera.CameraControls%2BCameraSetting,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22Position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%20-0.12,%20%22y%22:%202.6,%20%22z%22:%201.0%20},%20%22Rotation%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableQuaternion,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%200.4422887,%20%22y%22:%200.0,%20%22z%22:%200.0,%20%22w%22:%200.896872759%20},%20%22FOV%22:%203.0%20},%20%22cameraSettingTopView%22:%20{%20%22$type%22:%20%22Maroon.Physics.Optics.Camera.CameraControls%2BCameraSetting,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22Position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%20-0.12,%20%22y%22:%203.0,%20%22z%22:%202.08%20},%20%22Rotation%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableQuaternion,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%200.707106769,%20%22y%22:%200.0,%20%22z%22:%200.0,%20%22w%22:%200.707106769%20},%20%22FOV%22:%203.0%20},%20%22tableObjectParameters%22:%20{%20%22$type%22:%20%22System.Collections.Generic.List%601[[Maroon.Physics.Optics.TableObject.TableObjectParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null]],%20mscorlib,%20Version=4.0.0.0,%20Culture=neutral,%20PublicKeyToken=b77a5c561934e089%22,%20%22$values%22:%20[%20{%20%22$type%22:%20%22Maroon.Physics.Optics.TableObject.LightComponent.PointSourceParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22numberOfRays%22:%2040,%20%22rayDistributionAngle%22:%2022.0,%20%22enableMeshRenderer%22:%20true,%20%22waveLengths%22:%20null,%20%22position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%201.78,%20%22y%22:%200.0,%20%22z%22:%200.577%20},%20%22rotation%22:%20null%20},%20{%20%22$type%22:%20%22Maroon.Physics.Optics.TableObject.OpticalComponent.LensParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22R1%22:%200.08,%20%22R2%22:%20-0.08,%20%22d1%22:%200.002,%20%22d2%22:%200.002,%20%22Rc%22:%200.065,%20%22A%22:%201.458,%20%22B%22:%203540.0,%20%22position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%201.866,%20%22y%22:%200.0,%20%22z%22:%200.577001035%20},%20%22rotation%22:%20null%20},%20{%20%22$type%22:%20%22Maroon.Physics.Optics.TableObject.OpticalComponent.EyeParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22f%22:%200.024,%20%22position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%201.9,%20%22y%22:%200.0,%20%22z%22:%200.577%20},%20%22rotation%22:%20null%20}%20]%20}%20}](https://maroon.tugraz.at/build/web/?LoadScene=Optics#config={%20%22$type%22:%20%22Maroon.Physics.Optics.Manager.OpticsParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22presetNameTranslationKey%22:%20%22Magnifying%20Glass%22,%20%22rayThickness%22:%200.15,%20%22cameraSettingBaseView%22:%20{%20%22$type%22:%20%22Maroon.Physics.Optics.Camera.CameraControls%2BCameraSetting,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22Position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%20-0.12,%20%22y%22:%202.6,%20%22z%22:%201.0%20},%20%22Rotation%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableQuaternion,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%200.4422887,%20%22y%22:%200.0,%20%22z%22:%200.0,%20%22w%22:%200.896872759%20},%20%22FOV%22:%203.0%20},%20%22cameraSettingTopView%22:%20{%20%22$type%22:%20%22Maroon.Physics.Optics.Camera.CameraControls%2BCameraSetting,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22Position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%20-0.12,%20%22y%22:%203.0,%20%22z%22:%202.08%20},%20%22Rotation%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableQuaternion,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%200.707106769,%20%22y%22:%200.0,%20%22z%22:%200.0,%20%22w%22:%200.707106769%20},%20%22FOV%22:%203.0%20},%20%22tableObjectParameters%22:%20{%20%22$type%22:%20%22System.Collections.Generic.List%601[[Maroon.Physics.Optics.TableObject.TableObjectParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null]],%20mscorlib,%20Version=4.0.0.0,%20Culture=neutral,%20PublicKeyToken=b77a5c561934e089%22,%20%22$values%22:%20[%20{%20%22$type%22:%20%22Maroon.Physics.Optics.TableObject.LightComponent.PointSourceParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22numberOfRays%22:%2040,%20%22rayDistributionAngle%22:%2022.0,%20%22enableMeshRenderer%22:%20true,%20%22waveLengths%22:%20null,%20%22position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%201.78,%20%22y%22:%200.0,%20%22z%22:%200.577%20},%20%22rotation%22:%20null%20},%20{%20%22$type%22:%20%22Maroon.Physics.Optics.TableObject.OpticalComponent.LensParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22R1%22:%200.08,%20%22R2%22:%20-0.08,%20%22d1%22:%200.002,%20%22d2%22:%200.002,%20%22Rc%22:%200.065,%20%22A%22:%201.458,%20%22B%22:%203540.0,%20%22position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%201.866,%20%22y%22:%200.0,%20%22z%22:%200.577001035%20},%20%22rotation%22:%20null%20},%20{%20%22$type%22:%20%22Maroon.Physics.Optics.TableObject.OpticalComponent.EyeParameters,%20Maroon.Experiments.OpticsSimulations,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22f%22:%200.024,%20%22position%22:%20{%20%22$type%22:%20%22Maroon.Utils.SerializableVector3,%20Maroon.ReusableScripts.Utils,%20Version=0.0.0.0,%20Culture=neutral,%20PublicKeyToken=null%22,%20%22x%22:%201.9,%20%22y%22:%200.0,%20%22z%22:%200.577%20},%20%22rotation%22:%20null%20}%20]%20}%20})
