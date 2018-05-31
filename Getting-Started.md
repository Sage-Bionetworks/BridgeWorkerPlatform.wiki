This guide assumes you have git, Java, and an IDE set up, and that you have already set up [Bridge Server](https://github.com/Sage-Bionetworks/BridgePF/wiki/bootstrap). This guide also assumes you know how to set up Bridge accounts and that you know how to use AWS.

# Configuration and Credentials

Most of the Worker Platform's configuration is the same as the Exporter's configuration. For the most part, you can follow the same steps as https://github.com/Sage-Bionetworks/Bridge-Exporter/wiki/Bootstrapping-Guide with the following differences:

* The configuration file for the Worker Platform is BridgeWorkerPlatform.conf. If looks the same as BridgeExporter.conf, except you don't need to include the DDB prefix or attachment bucket.
* To override your SQS queue, use _local.workerPlatform.request.sqs.queue.url_.
* You don't need to bootstrap any DynamoDB tables.

Note: You can share the same Synapse account between the Exporter and the Worker Platform.

# Configuring Individual Workers

In order to run workers on the worker platform, those individual workers will also need to be configured. For more information, see the respective guides at:

* https://github.com/Sage-Bionetworks/Bridge-FitBit-Worker/wiki/Getting-Started
* https://github.com/Sage-Bionetworks/Bridge-Reporter/wiki/Getting-Started
* https://github.com/Sage-Bionetworks/BridgeUserDataDownloadService/wiki/Getting-Started
* https://github.com/Sage-Bionetworks/BridgeActivityNotificationWorker/wiki/Getting-Started

Note that we are currently working on consolidating all of the sub-projects into one mega-project (this one). See https://sagebionetworks.jira.com/browse/BRIDGE-2164

# Updating Individual Workers Locally

In the worker project you want to update, run `mvn install`. This will build and publish your changes to your local Maven repository. Now, your Worker Platform should automatically pick up the update. If the Worker Platform is already running, you'll need to restart the Worker Platform to pick up the update.

Note: Before you submit for code review, you should bump the Worker's version number in Maven. This way, the Maven builds don't conflict.

# Running the Worker Platform

In the root of the BridgeWorkerPlatform project, simply run `mvn spring-boot:run`.