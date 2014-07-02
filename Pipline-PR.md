# Pipeline PR #

## Overview ##

GATE controllers can by default be nested: a controller can be added as a PR to an existing controller in default GATE. However, if the containing controller is saved, the contained controller is saved with it. Therefore, when the containing controller is loaded again, the contained pipeline is loaded from this file, not the file from which the contained pipeline was original loaded from. This makes it impossible to maintain the containing and the containing pipelines separately and thus prevents true modular development.

In order to develop nested pipelines in a modular way, it is necessary to keep the nested pipelines separated from the containing pipeline. Each time the containing pipeline is loaded or re-initialized, the nested pipeline should get re-loaded from its original URL. That way the nested pipeline can be maintained separately and used by several containing pipelines which will always get the newest version.

The Pipeline PR allows you to do exactly this: each Pipeline PR is associated with the URL of a nested pipeline. If the Pipeline PR is added to a containing pipeline, the nested pipeline will be loaded from the URL specified for the PR.

When the containing pipeline is saved, only the PR with the specified URL is saved. When the containing pipeline is loaded again, the PR takes care of loading the nested pipeline from its URL again. 

The Pipeline PR can also help with parametrization and configuration of the pipeline it loads: if the runtime parameter `configFileUrl` is specified, the information in that configuration file is used to set runtime parameters of the loaded pipeline, set java properties, enable or disable a PR in the pipeline, or to set document features. See [[Configuration File Format]]

## Init Time Parameters ##

* `pipelineFileURL` (URL, no default): the file URL of the pipeline file (.gapp, .xgapp) to load. Every time the PR is re-initialized, the currently loaded pipeline is removed and a fresh copy is loaded from that URL and initialized.

## Runtime Parameters ##

* `configFileUrl` (URL, no default): the file URL of a configuration that controls how to change the run-time parameters of the loaded pipeline, set document features etc. See [[Configuration File Format]]. If the java property `at.ofai.gate.modularpipelines.configFile` is non-empty, the value of this property will used instead of the the `configFileUrl` parameter. This allows a pipeline to get re-used with different configuration files.
* `pipelineParameters` (FeatureMap, no default): this allows to specify key-value pairs that will be used to overwrite the run-time parameters of the PRs that are included in the loaded pipeline. The value of this parameter is a feature map of key/value pairs. Each key must specify the name of the PR and the name of the parameter to be overwritten in the form PRName->ParmName (PR name followed "->" followed by the parameter name). Note that case and whitespace is significant! The value is the representation of the parameter value that would be used directly with the respective PR. The overriding paramter is used for each run of the pipeline and after each run, the original settings are restored. The value for a parameter can contain variables which are replaced by actual values (this is not yet fully implemented and only at most one single variable can occur per parameter value at the moment). The possible variables are:
* `$env{envvar}` where `envvar` is the name of an existing environment variable is replaced by the value of that environment variable
* `$prop{propname}` where propname is the name of a java property is replaced by the value of that java property 
