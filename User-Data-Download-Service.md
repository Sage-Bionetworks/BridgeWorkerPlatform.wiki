This guide assumes you are familiar with Bridge (Server and Exporter) and Synapse, and that you have already followed or are concurrently following the [BridgeWorkerPlatform Getting Started guide](https://github.com/Sage-Bionetworks/BridgeWorkerPlatform/wiki/Getting-Started).

# Configuration

In your home directory, create a file called `BridgeUserDataDownloadService.conf`. This file should look like

    bridge.env=local
    bridge.user=your-username-here

    bridge.worker.study=your-worker-account-here
    bridge.worker.email=your-worker-account-here
    bridge.worker.password=your-worker-account-here

    local.synapse.map.table = local-UserName-SynapseTables

bridge.env and bridge.user should match those in your BridgeWorkerPlatform.conf. The Bridge Worker account credentials can be different if you desire, but there's no reason not to share the same worker account. (NOTE: These configs are entirely redundant with BridgeWorkerPlatform configs. See https://sagebionetworks.jira.com/browse/BRIDGE-2087)

local.synapse.map.table should match the DDB prefix defined in your [BridgeExporter config](https://github.com/Sage-Bionetworks/Bridge-Exporter/wiki/Bootstrapping-Guide#configuration-files) plus the standard SynapseTables table name. For example, if your username is DwayneJeng, then your Bridge Exporter DDB prefix is most likely local-DwayneJeng-, so local.synapse.map.table should be set to "local-DwayneJeng-SynapseTables".

You may also optionally override local.userdata.bucket if you want to isolate your UDD bucket from other dev environments.

# Bootstrap DynamoDB Tables

You'll need to create a DynamoDB table called local-(username)-SynapseSurveyTables. The username should match the bridge.user in your BridgeUserDataDownloadService.conf file. For example, if your username is DwayneJeng, the DynamoDB table should be called local-DwayneJeng-SynapseSurveyTables.

This table should have the hash key studyId (string). Don't worry about rows or other columns. User Data Download automatically handles an empty table.

# Testing UDD

1. Ensure the Bridge Server (and its dependencies such as Redis and MySQL) and the Worker Platform are both running.
2. Sign into Bridge with a consented participant account (ideally one that has submitted health data that has been exported to Synapse).
3. Using an HTTP tool such as [Postman](https://www.getpostman.com/), make a `POST /v3/users/self/emailData` to Bridge Server with the following body:

        {
          "startDate":"2018-01-01",
          "endDate":"2018-01-31"
        }

    The start and end date are calendar dates in YYYY-MM-DD format that represent the range of your download request, inclusive of both dates.
4. UDD will handle your request asynchronously. After about a minute or so, the logs will say "Sent email to account [accountId] with SES message ID [messageId]". In a few moments, you should have your results in your email account.