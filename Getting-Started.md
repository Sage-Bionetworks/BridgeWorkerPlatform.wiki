This guide assumes you have git, Java, and an IDE set up, and that you have already set up [Bridge Server](https://github.com/Sage-Bionetworks/BridgePF/wiki/bootstrap). This guide also assumes you know how to set up Bridge accounts and that you know how to use AWS.

# Configuration and Credentials

Most of the Worker Platform's configuration is the same as the Exporter's configuration. For the most part, you can follow the same steps as https://github.com/Sage-Bionetworks/Bridge-Exporter/wiki/Bootstrapping-Guide with the following differences:

* The configuration file for the Worker Platform is BridgeWorkerPlatform.conf. If looks the same as BridgeExporter.conf, except you don't need to include the DDB prefix or attachment bucket.
* To override your SQS queue, use _local.workerPlatform.request.sqs.queue.url_.
* You don't need to bootstrap any DynamoDB tables.

Note: You can share the same Synapse account between the Exporter and the Worker Platform.

# Configuring Individual Workers

In order to run workers on the worker platform, those individual workers will also need to be configured. For more information, see the respective guides at:

* TODO

# Running the Worker Platform

In the root of the BridgeWorkerPlatform project, simply run `mvn spring-boot:run`.