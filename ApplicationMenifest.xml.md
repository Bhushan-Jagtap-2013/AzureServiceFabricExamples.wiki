Location: In visual studio, go to application, then ApplicationPackageRoot, then ApplicationMenifest.xml
- Includes a section called Parameters, which is configurable values for whole application.
- Service Manifest import: Indicate services within application.
- Default services section: Services SF should start when application starts.
- Let us configure the partitions. TargetReplicaSetSize and MinReplicaSetSize.
- Partition schema - UniformInt64Partition - to address partition
- PartitionCount = [] and Square Bracket are mapped to Parameter section.


How to change parameter values?
- Go to ApplicationParameter section in ECommerce application
- This folder contains the parameter values. Change those to whatever you like. e.g. Local.5node.xml
- We can provide a key to select which partition to connect to using inter service communication.


Field information
- ServiceManifestImport specifies the service manifest location.
- ContainerHostPolicies - Specifies port and storage volumes mapped.
