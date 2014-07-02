#GATE ModularPipelines Plugin

The GATE Modular Pipelines Plugin supports two important aspects of developing GATE pipelines, especially more complex pipelines:
* Support modular development, where building blocks can be developed independently and combined to increasingly larger pipelines.
* Support parametrisation of pipelines through config files and/or java properties and/or environment variables. Rather than having to update runtime parameters this allows to control how exactly the PRs in a pipeline work from outside the pipeline.

## Modularization ##
This works by representing each contained pipeline as a Processing Resource ("Pipeline" PR) which refers to a a pipeline file. Thus a nested pipeline gets loaded into the containing pipeline via the Pipeline PR and the nested pipeline can in turn contain Pipeline PRs that may load still further nested pipelines. 

## Parametrization ##
This is supported in several ways:
* The `ParametrizedCorpusController` is a modified version of a `ConditionalCorpusController` and it is associated with a configuration file that will be used to change runtime parameters of its PRs, or set document features. The plugin adds a menu entry to the GUI to change an existing `ConditionalCorpusController` to a `ParametrizedCorpusController`.
* The `Pipeline` PR also can use a configuration file to change the runtime parameters of the PRs in the loaded pipeline or set document features. This will even work with standard GATE controllers that get loaded by the PR. If a `ParametrizedCorpusController` gets loaded, the `Pipeline` PR recognizes this and does not apply the settings twice.
* The `SetParametersAndFeatures` PR can be used to change the runtime parameters of the containing controller based on a configuration file. This makes it easy to make an existing pipeline configurable without changing the controller type. 
* The `SetParmsAndFeatures` 

You can find more information in the following Wiki pages:
* [[Pipline PR]]: The "Pipeline" processing resource allows including sub-pipelines getting re-presented as processing resources in a main pipeline and allows setting run-time parameters and document features from a config file.
* [[ParametrizedPipeline]]: A conditional corpus controller that can be configured from a config file.
* [[SetParametersAndFeatures PR]]: a processing resource to set run-time parameters and document features from a config file.
* [[Downloads]]: released versions and a log of important changes
* [[Installation]]: how to install the plugin
* [[Build]]: how to build the plugin
* [[LicenseDetails]]: information about the license of this plugin and any included JAR files

