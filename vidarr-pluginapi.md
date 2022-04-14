# Purpose
Supports plugins to allow vidarr instances to interact with a variety of other systems.
See [Plugin Developer's Guide](https://github.com/oicr-gsi/vidarr/blob/master/plugin-guide.md)

# Design

# Interfaces
## [OutputProvisioner](https://github.com/oicr-gsi/vidarr/blob/master/vidarr-pluginapi/src/main/java/ca/on/oicr/gsi/vidarr/OutputProvisioner.java)
Collects output data from a workflow and pushes it into a data store.

### Implementations
* [NiassaOutputProvisioner](https://github.com/oicr-gsi/vidarr/wiki/NiassaOutputProvisioner)


## [WorkflowEngine](https://github.com/oicr-gsi/vidarr/blob/master/vidarr-pluginapi/src/main/java/ca/on/oicr/gsi/vidarr/WorkflowEngine.java)
Defines an engine that knows how to execute workflows and track the results.


# Major Code Paths

# Plugins
* [vidarr-cromwell](https://github.com/oicr-gsi/vidarr/wiki/vidarr-cromwell)
* [vidarr-prometheus](https://github.com/oicr-gsi/vidarr/wiki/vidarr-prometheus)
* [vidarr-niassa](https://github.com/oicr-gsi/vidarr/wiki/vidarr-niassa)