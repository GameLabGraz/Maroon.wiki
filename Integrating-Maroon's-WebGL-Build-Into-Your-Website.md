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
Similar to the [loading of experiment configurations via Javascript](./Integrating-Maroon's-WebGL-Build-Into-Your-Website#load-experiment-configurations-via-javascript), a config can also be loaded via a [JSON string](./experiment-config-json) passed in the URL fragment (i.e. the part of an URL after the `#`). 
**Supported Experiments:**
* Optics