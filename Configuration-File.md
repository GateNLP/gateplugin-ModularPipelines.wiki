# Configuration File #

The configuration file is a <a href="http://en.wikipedia.org/wiki/YAML">YAML</a> file which must have the follogin format:

The file must contain a list of zero or more settings. Each setting consists of several key/value assignments. Depending on what is set, there are different keys that must be included in the setting.
In addition to the list elements and each key/value pair in each list element there may be any number of 
comment lines (starting with a point character `#`) or empty lines.
Each setting has the following generic format:
```
- set: <what>
  <key1>: <value1>
  ...
```
where `<what>` specifies what should get changed, possible values are `prparm` (PR runtime parameter), `docfeature` (document feature), `propset` (java property), `prrun` (pr running enabled flag), `prinit` (pr init parameter), `inheritconfig` (use same config for sub-pipelines, except for init parameters). Depending on the `<what>` value, there will be different `<key>`s that need to be set.  See below for details.

Note: YAML supports the conversion of values in the configuration file to Java objects. Therefore it can make a difference if you specify `12` or `"12"` or `true` or `"true"` for a parameter. 

## PR Runtime Parameter ##

```
- set: prparm
  controller: <controllerName>
  prname: <processingResourceName>
  name: <runtimeParameterName>
  value: <runtimeParameterValue>
```

Runtime parameters are set everytime the execute() method for a pipeline is invoked. This is once for the whole corpus for the outermost pipeline, but once for each document for sub-pipelines.

## PR Init Parameter ##

```
- set: prinit
  controller: <controllerName>
  prname: <processingResourceName>
  name: <initParameterName>
  value: <initParameterValue>
```
This will only work when a parametrizable pipeline is loaded and a config file is specified for that pipeline. Init parameters will not get changed if the config file is changed for a loaded pipeline or if the `inheritconfig` setting is used to change the config file of sub-pipelines (this happens after the sub-pipelines are loaded, so too late to change the init parameters). 

Init parameters are set during the de-serialization of a pipeline file.

### Document Feature ###

```
- set: docfeature
  name: <documentFeatureName>
  override: true/false
  value: <documentFeatureValue>
````

The `override` parameter is optional, default setting is `true`. If set to false, the feature will not be overriden by the pipeline if it is already set to some value. 

Document features are set right before the first component in a pipeline is run for a document, both in the main pipeline and in sub-pipelines. 

### Java property ###
```
- set: propset
  name: <propertyName>
  value: <propertyValue>
```

Java properties are set when a config file is loaded (either at the end of initialization of the pipeline or when the config file URL is re-set). Note that re-setting the config file or clearing the config file will not clear any of the java properties which have been set earlier, to do this a config file must be loaded which explicitly clears the properties.

## PR Running Mode Flag ##

This can be used to set the running mode for a PR to true (always run) or false (never run).

```
- set: prrun
  controller: <controllerName>
  prname: <processingResourceName>
  value: true|false
```

Run modes are set at the same time as runtime parameters are set: everytime the execute() method for a pipeline is invoked. This is once for the whole corpus for the outermost pipeline, but once for each document for sub-pipelines.

## Force Config File for Sub-Pipelines ##

```
- set: inheritconfig
```

If this setting occurs in a config file, an attempt will be made to use the same config file for all sub-pipelines and their sub-pipelines, overriding whatever config file may have been originally set for them. This will have no effect on any init parameters and it will only work if all direct and indirect sub-pipelines are parametrizable pipelines. If a parametrizable pipeline has a sub-pipeline which is some other kind of controller and this in turn contains a parametrizable pipeline, this nested pipeline will not be affected by the inheritconfig setting. 