# 1.7.0
## (New) Kafka Step Library
* Added a step to write a DataFrame to a Kafka Topic
* Migrated KafkaPipelineDriver from metlaus-core
* Publish single message to Kafka topic
## (New) Google Cloud Step Library
* PubSub streaming pipeline driver
* GCSFileManager for working with GCS
* GCSSteps with support for DataFrames
* PubSub Steps DataFrame writeToStream
* Publish single message to PubSub
* Provide GCP implementations for the new Credentials API
## AWS Step library
* Fixed an issue with writing empty files
* Increased multipart upload size from 5M to 50M in S3OutputStream
* Added a step to write a DataFrame to a Kinesis stream
* Fixed several issues with the KinesisPipelineDriver
* Fixed several issue related to S3 paths
* Publish single message to Kinesis
* Provide AWS implementations for the new Credentials API
## Common Step Library
* Added a new Scala step that takes a map of values with type derivation
* Added a new Javascript step that takes a map of values
* Added two new string replace steps
* Added steps to load and save using DataFrame options
* Introduced a new JSONSteps library for working with JSON.
* TransformationSteps now expose common transforms: selectExpressions, addColumn, addColumns, dropColumns, join, groupBy, and union.
* JDBCSteps add three more steps: getConnection, executeSql and closeConnection
## Core
* Step types are now case insensitive
* Fixed an issue when a None is returned, the default value is now used
* Support simple method execution in mappings
* Fixed an issue where an inline list within an inline map would not get expanded
* Introduced StreamingDataParser API to allow more control over the streaming drivers parsing incoming data
* Spark 3 is now supported
* Added the ability to use the alternate mapping (||) syntax in an inline map/list
* Introduced new Credential API to make managing credentials easier
* Created new StepParameters annotation to make documenting parameters easier. This includes a description field for parameters.
* HttpRestClient can now be configured to accept self signed certificates for HTTPS connections.
* Step Groups may now specify the _stepGroupResult_ parameter at the pipeline level or add a parameter of type _result_ which will allow specifying a single result instead of the map of results. The mapped results will be placed in the secondary return type.
* Added new step parameter type: scalascript. Step parameters with this type will be executed as a script, with the resulted passed to the step.
* Added castToType method, which will handle type conversions for numeric, boolean, and string types. The conversions will be applied to the return value of the mapParameter method.
* Ability to specify custom JSON4s serializers within the Application JSON.
* Exposed execution results to the driver.
* Added the ability for drivers to automatically retry failed execution plans.
* PipelineContext has a new function to retrieve a global value and automatically cast to a type: getGlobalAsType[T]
* Step audit metrics now contain the start/end Spark executor count
* Provided default implementations for two deprecated functions in DriverSetup: pipelines and initialPipelineId
* Removed two deprecated functions form the ApplicationDriverSetup: pipelines and initialPipelineId
## Metadata Extractor
* MetadataExtractor and DependencyResolver utilities will now allow self signed certificates when making calls to HTTPS URLs.
* DependencyResolver will now attempt to retry a copy in the event the copy fails.
## Breaking Changes
* PipelineStepMapper _mapByType_ function signature has changed. This only affects custom mappers.

# 1.7.1
* Updated documentation including the application example
* Fixed an issue with populating lists
* Fixed an issue with scalascript steps to fail when passed an enumeration value
* Fixed an issue where PipelineContext functions getGlobalAs and GetGlobalString did not recognize GlobalLinks
* Fixed an issue where PipelineContext.getGlobals failed if the value was None

# 1.7.2
* [Enhance Copy Step Jar To Local](https://github.com/Acxiom/metalus/issues/176)
* [DependencyManager fails to download jar](https://github.com/Acxiom/metalus/issues/177)
* [Add Flatten DataFrame step to flatten nested fields](https://github.com/Acxiom/metalus/issues/178)
* [Add second generic type to StreamingDataParser to allow usage of DataSet[R]](https://github.com/Acxiom/metalus/issues/181)
* [Globals should not expand the returned value unless it is a global link](https://github.com/Acxiom/metalus/issues/182)
* [ApplicationDriverSetup should use globals and parameters in credentialProvider function](https://github.com/Acxiom/metalus/issues/186)
* [Add exception to PipelineExecutionResult](https://github.com/Acxiom/metalus/issues/193)
* [nextStepOnError fails inside fork group](https://github.com/Acxiom/metalus/issues/196)
* [S3FileManager fails when key/secret not provided](https://github.com/Acxiom/metalus/issues/197)
* Added support for DataSet
* Added new parameter _processEmptyRDD_ within streaming drivers to allow pipelines to be executed after each window has been reached
* Added a CSVSteps to the common steps library for working with CSV data