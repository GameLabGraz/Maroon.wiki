Please follow the instructions under [Build Instructions](./build-instructions) to find out how you can get a WebGL build of Maroon. Once you have a build, upload it to your server. Maroon also has a few features that can help you integrate it into your website. Alternatively you can also use some (not all though) of the features with our web build hosted at [https://maroon.tugraz.at/build/web/](https://maroon.tugraz.at/build/web/).

# Overview
The following table provides an overview regarding which features are available and their requirements. 
> :warning: Please note that the experiment configuration loading is not supported for all experiments: Config loading support for an experiment via one method does not automatically imply the config loading support via other methods.

| Feature                            | Works with the <br> [TU Graz Web Build](https://maroon.tugraz.at/build/web/) | Works When Hosting <br> the Web Build Yourself |
| ---------------------------------- | ---------------------------------------------------------------------------- | ---------------|
| Linking to experiments             | :white_check_mark: | :white_check_mark: |
| Experiment Config via File         | :no_entry:         | :white_check_mark: |
| Experiment Config via Javascript   | :no_entry:         | :white_check_mark: |
| Experiment Config via URL Fragment | :white_check_mark: | :white_check_mark: |


# Linking to Experiments

Linking to a specific experiment will automatically start the experiment once Maroon has loaded. For example, [this link](https://maroon.tugraz.at/build/web/?loadScene=FaradaysLaw) automatically loads the Faraday's Law experiment.

To load a specific experiment, simply append the following text to the URL where Maroon is hosted:
`?loadScene=ExperimentName`.
For example, if Maroon is hosted on `https://maroon.tugraz.at/build/web/`, and you want to load the Pendulum experiment, the URL becomes 
`https://maroon.tugraz.at/build/web/?loadScene=Pendulum`.


# Load Experiment Configurations
### Load Experiment Configurations via Files Stored on your Webserver

### Load Experiment Configurations via Javascript
### Load Experiment Configurations via URL fragments