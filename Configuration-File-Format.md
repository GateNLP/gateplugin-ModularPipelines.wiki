# Configuration File Format #

The configuration file can be either a Java property file (support for this format may get discontinued in the future) or a <a href="http://en.wikipedia.org/wiki/YAML">YAML</a> file with simple settings in a specific format.

## YAML Format ##

The file must contain a list of zero or more settings. Each setting consists of several key/value assignments. Depending on what is set, there are different keys that must be included in the setting.
In addition to the list elements and each key/value pair in each list element there may be any number of 
comment lines (starting with a point character `#`) or empty lines.
Each setting has the following generic format:
```
- set: <what>
  <key1>: <value1>
  ...
```
where `<what>` specifies what should get changed, possible values are `prparm` (PR runtime parameter), `docfeature` (document feature), `propset` (java property), `prrun` (pr running enabled flag). Depending on the `<what>` value, there will be different `<key>`s that need to be set.  See below for details.

Note: YAML supports the conversion of values in the configuration file to Java objects. Therefore it can make a difference if you specify `12` or `"12"` or `true` or `"true"` for a parameter. 

### PR Runtime Parameter ##

```
- set: prparm
  controller: <controllerName>
  prname: <processingResourceName>
  name: <runtimeParameterName>
  value: <runtimeParameterValue>
```

### Document Feature ###

```
- set: docfeature
  name: <documentFeatureName>
  value: <documentFeatureValue>
````

### Java property ###
```
- set: propset
  name: <propertyName>
  value: <propertyValue>
```

## PR Running Enabled Flag ##
```
- set: prrun
  controller: <controllerName>
  prname: <processingResourceName>
  value: true|false
```

## Java Property File Format ##

This file type is still supported but will probably be discontinued in the future! Do not use this format!

Since each setting requires several key/value pairs, the java property name is used to group key/value pairs that belong together for one setting. Each property in the file has the following format:
```
<what>.[<settingId>.]<key>: <value>
```
Where `<what>` is one of `prparm` (set PR runtime parameter), `propset` (set java property), `docfeature` (set document feature), `<settingId>` is some arbitrary string that uniquely identifies all the key/value pairs for this setting (only for `prparm`) and `<key>` and `<value>` is the specific key/value pair to set. See below for the details for each type of setting.

### PR Runtime Parameter ###

```
prparm.<settingId>.controller: <controllerName>
prparm.<settingId>.prname: <processingResourceName>
prparm.<settingId>.name: <runtimeParameterName>
prparm.<settingId>.value: <runtimeParameterValue>
```

### Document Feature ###
```
docfeature.<featureName>: <featureValue>
```
Only values of type String can be set this way. To set values of other types use the YAML format!

### Java Property ###
```
propset.<propertyName>: <propertyValue>
```