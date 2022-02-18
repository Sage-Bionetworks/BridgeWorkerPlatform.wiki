NOTE: Before cloning the contents of this repository, please see https://sagebionetworks.jira.com/wiki/spaces/IT/pages/802881544/Using+GitHub

NOTE: Some of the information on this wiki page assumes that https://github.com/Sage-Bionetworks/BridgeWorkerPlatform/pull/47 has been merged.

This guide assumes you have git, Java, and an IDE set up, and that you have already set up [Bridge Server](https://github.com/Sage-Bionetworks/BridgePF/wiki/bootstrap). This guide also assumes you know how to set up Bridge accounts and that you know how to use AWS.

# Configuration and Credentials

Most of the Worker Platform's configuration is the same as the Exporter's configuration. For the most part, you can follow the same steps as https://github.com/Sage-Bionetworks/Bridge-Exporter/wiki/Bootstrapping-Guide with the following differences:

* The configuration file for the Worker Platform is BridgeWorkerPlatform.conf. If looks the same as BridgeExporter.conf, except you don't need to include the DDB prefix or attachment bucket.
* To override your SQS queue, use _local.workerPlatform.request.sqs.queue.url_.
* You don't need to bootstrap any DynamoDB tables. (Note: This isn't true until [this pull request](https://github.com/Sage-Bionetworks/BridgeWorkerPlatform/pull/74) is merged.)

Note: You can share the same Synapse account between the Exporter and the Worker Platform.

You'll also need to add the following configuration:

    local.synapse.map.table = local-UserName-SynapseTables
    local.synapse.meta.table = local-UserName-SynapseMetaTables

local.synapse.map.table should match the DDB prefix defined in your [BridgeExporter config](https://github.com/Sage-Bionetworks/Bridge-Exporter/wiki/Bootstrapping-Guide#configuration-files) plus the standard SynapseTables table name. For example, if your username is DwayneJeng, then your Bridge Exporter DDB prefix is most likely local-DwayneJeng-, so local.synapse.map.table should be set to "local-DwayneJeng-SynapseTables".

You may also optionally override local.userdata.bucket if you want to isolate your UDD bucket from other dev environments.

# Configuring Individual Workers

In order to run workers on the worker platform, those individual workers will also need to be configured. For more information, see the respective guides at:

* [FitBit Worker](FitBit-Worker)
* [Notification Worker](Notification-Worker)
* [Reporter](Reporter)
* [User Data Download Service](User-Data-Download-Service)

# Running the Worker Platform

In the root of the BridgeWorkerPlatform project, simply run `mvn spring-boot:run`.

## Debugging

Run `mvn spring-boot:run -Drun.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005"`

This will start the Bridge Worker with remote debugging on port 5005 (the default debugging port in most IDEs).

**NOTE:** In Spring Boot v2.0 and above, they changed how to pass jvm args. When we update to Spring Boot v2.0 (or above), we'll need to update this doc as per [Spring Boot documentation](https://docs.spring.io/spring-boot/docs/current/maven-plugin/examples/run-debug.html)