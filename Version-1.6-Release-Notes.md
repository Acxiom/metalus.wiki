# 1.6.0
* Improved Documentation
* Implemented _Global Links_ - the ability to provide shortcuts when mapping assets across pipelines and executions
* Metadata Extractor is now extensible
  * Added the ability to extract pipeline json from a jar and push it to an API
* PipelineManager will now look for pipeline JSON on the classpath (metadata/pipelines) if all other methods fail.
* ApplicationUtils will now use PipelineManager to find pipelines that aren't part of the execution or the appliction level pipelines.
* Provided a mechanism that allows a step to update it's metrics without using a PipelineListener
* Added build profiles to make building different versions easier.
* Created the metalus-mongo step library
* Created steps to persist, unpersist, add a recordId to records and add a static column to a DataFrame
* Created several pipelines within the metalus-common step library
  * SG_SftpToHdfs - A step group pipeline that will download a file from SFTP to HDFS and open it as a DataFrame
  * DownloadToBronzeHdfs - A pipeline that will download a file from SFTP to HDFS and write the data as parquet
* Added a new function to the HttpRestClient that allows posting a JSON string (configurable) to a path.
* Exposed a helper function to load an HttpRestClient from command line parameters through DriverUtils.
* DriverUtils.loadJsonFromFile will now provide parameters when initializing the class.
* **Bugfix** - ApplicationUtils performs a deeper check when looking at class overrides to avoid failing on empty objects.
* **Bugfix** - When converting a JSON document to a case class where an attribute is null, the null is interpreted as a valid value.
* **Bugfix** - Exceptions thrown in a fork/join do not get logged
* **Bugfix** - Marked metalus-core dependency in metalus-common as provided
* **Bugfix** - Fixed an issue where class constructors with default parameters failed to load
# 1.6.2
* S3FileManager authentication is now optional
* FileManager now has a list directory function
* Dependency Manager script can now download jars instead of requiring them to be local.
* Dependency Manager now logs a warning when two versions of the same dependency are found.
* Dependency Manager now handles alphanumeric versions.
* Exposed HttpRestClient functions in ApiSteps.
* None will now be injected to an Option parameter when a valid mapping cannot be found.
* Step resolution code will now honor 'pkg' attribute of step metadata.
* All step packages will be scanned when a step function cannot be found in the first object it encounters.
* **Bugfix** - Metadata extractor no longer includes dependencies during extraction
* **Bugfix** - Handle errors from metadata-extractor and dependency-resolver scripts
* **Bugfix** - DependencyManager now handles alphanumeric versions.
# 1.6.3
* Decrease the size of Metalus Application jar
* Added steps/functions to retrieve last modified date and headers for a path
* Improved dependency management features
* Added ability to pass in log levels for custom classes using the customLogLevel command line parameter
* Changed runtime mapping parameter recursive behavior
* SFTPSteps and SFTPFileManager now take a timeout (input parameters are now options)
* **Bugfix** - Improved the metalus-utils scripts to handle log messages better
# 1.6.4
* Dependency Resolver has been optimized to pull a resource once when it is referenced by multiple step libraries
* MavenDependencyResolver closes connections that previously were left open
* User can now define where jars are staged during metadata extraction rather than the default _staging_ directory
* Added option to clean staging directory after process complete
* Added new common steps: _RepartitionDataFrame_ and _SortDataFrame_
* Added _SessionAuthorization_ to allow authenticating to a url that sets a cookie header (session)
* DataFrame reader and writer options are now optional
* Added an additional classpath option to the metadata-extractor script for jars not in dependencies.json
* Added _StringSteps_ to the common step library for working with strings
* **Bugfix** Passing the _--repo_ flag to the metadata-extractor script was not being honored
* **Bugfix** Enabled metalus-aws metadata extraction
* **Bugfix** Fixed an issue where hadoop annotations were causing step metadata extractor to fail.
# 1.6.5
* Added the ability to pass the parent pipeline globals to the step group pipeline (useParentGlobals)
* ApplicationDriverSetup now pass the value of _validateArgumentTypes_ when loading classes
* **Bugfix** Key not found when using branch steps in a step group pipeline
* **Bugfix** Issue with the list wrapping code
# 1.6.6
* Introduced _nextStepOnError_ as a way to control flow when a step throws an error but the pipeline should not just stop
* Introduced _LastStepId_ as a way to access the response of the last step when it is not known. Useful when using _nextStepOnError_
* **Bugfix** Fixed issue when a newer version of a jar is found, it was appending instead of overwriting
* **Bugfix** Fixed mapByType to return None when the value is missing and the target parameter takes an Option