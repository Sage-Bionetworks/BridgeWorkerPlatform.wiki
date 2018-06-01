This guide assumes you are familiar with Bridge, and that you have already followed or are concurrently following the [BridgeWorkerPlatform Getting Started guide](https://github.com/Sage-Bionetworks/BridgeWorkerPlatform/wiki/Getting-Started).

# Bootstrap DynamoDB Tables

You'll need to create the following DynamoDB tables:

* local-(username)-NotificationConfig w/ hash key studyId (string).
* local-(username)-NotificationLog w/ hash key userId (string) and range key notificationTime (number).
* local-(username)-WorkerLog w/ hash key workerId (string) and range key finishTime (number).

The username should match the bridge.user in your BridgeWorkerPlatform.conf file. For example, if your username is DwayneJeng, the DynamoDB table should be called local-DwayneJeng-NotificationConfig (and so forth).

Don't worry about rows or other columns. The worker platform automatically handles an empty table.

# Configuring the Notifications Worker

Before the Notifications Worker can run, both the Bridge Study and the Notification Worker's DDB tables need to be configured. [NotificationTest.java](https://github.com/Sage-Bionetworks/BridgeWorkerIntegrationTests/blob/develop/src/test/java/org/sagebionetworks/bridge/exporter/integration/NotificationTest.java) creates a default setup in the api study. If you go that route, you can skip the next two steps.

## Bridge

Bridge needs to be configured with a study burst schedule. A few pre-requisites you'll need:

* A list of activity event IDs to represent the start of each study burst. (Enrollment can be used for the first one if the first study burst start date coincides with enrollment.)
* Data groups that are required for users to receive notifications (there must be at least one).
* A task ID representing the burst activity completion task.

An example study fragment you'll need looks like

    {
      ...
      "automaticCustomEvents": {
        "activityBurst2Start": "P13W",
        "activityBurst3Start": "P26W",
        "activityBurst4Start": "P39W",
        "activityBurst5Start": "P52W",
        "activityBurst6Start": "P65W",
        "activityBurst7Start": "P78W",
        "activityBurst8Start": "P91W",
        "activityBurst9Start": "P104W",
        ...
      },
      "dataGroups":["notification_group_A", "notification_unsubscribed", ...],
      "taskIdentifiers":["study-burst-task", ...],
      ...
    }

You'll also need to create the actual study burst schedule. See for example

    {
      "label":"Study Burst Schedule",
      "strategy":{
        "type":"SimpleScheduleStrategy",
        "schedule":{
          "scheduleType":"RECURRING",
          "eventId":"enrollment,custom:activityBurst2Start,custom:activityBurst3Start,custom:activityBurst4Start,custom:activityBurst5Start,custom:activityBurst6Start,custom:activityBurst7Start,custom:activityBurst8Start,custom:activityBurst9Start",
          "expires":"P1D",
          "interval":"P1D",
          "sequencePeriod":"P14D",
          "times":["00:00"],
          "activities":[
            {
              "label":"Study Burst Task",
              "task":{
                "identifier":"study-burst-task"
              }
            },
            ...
          ]
        }
      }
    }

Note that in the schedule, you need to pre-pend activity event IDs (other than "enrollment") with "custom:". For example, the activity event ID is "activityBurst2Start", but the schedule references it as "custom:activityBurst2Start".

## Worker

The NotificationConfig table needs the following attributes:

* **studyId** (String) The study ID you are configuring for study burst notifications. Example: "sage-mpower-2"
* **burstDurationDays** (Number) The length of each study burst in days. This is the number of days the study burst is active, not the full cycle between each burst. Example: 14
* **burstStartEventIdSet** (String Set) Set of activity event IDs that mark the start of each study burst. Example: ["enrollment", "custom:activityBurst2Start", "custom:activityBurst3Start", "custom:activityBurst4Start", "custom:activityBurst5Start", "custom:activityBurst6Start", "custom:activityBurst7Start", "custom:activityBurst8Start", "custom:activityBurst9Start"] Note that you need to pre-end activity event IDs (other than "enrollment") with "custom:". For example, the activity event ID is "activityBurst2Start", but the schedule references it as "custom:activityBurst2Start".
* **burstTaskId** (String) The task ID that represents completing today's activity burst. Example: "study-burst-task"
* **earlyLateCutoffDays** (Number) Number of days to determine when the cutoff is for "early burst" vs "late burst" messages. Example: 5
* **excludedDataGroupSet** (String Set) Data group that contains users that should not receive notifications, whether it's because they're unsubscribed or because they're in a different segment of the engagement study or otherwise. Example: ["notification_unsubscribed"]
* **missedCumulativeActivitiesMessagesByDataGroup** (String Map) Messages to send for users who miss cumulative activity days within a single study burst, keyed by data group. Example: {"notification_group_A":"We need you! Contribute to the mPower study today."}
* **missedEarlyActivitiesMessagesByDataGroup** (String Map) Messages to send to users who miss consecutive activity days early in the study burst, keyed by data group. Example: {"notification_group_A":"Don't forget your mPower burst has started! Use the daily activities to focus on your health."}
* **missedLaterActivitiesMessagesByDataGroup** (String Map) Messages to send to users who miss consecutive days late in the study burst, keyed by data group. Example: {"notification_group_A":"You are doing great! Don’t forget to complete your daily check-in."}
* **notificationBlackoutDaysFromStart** (Number) Number of days at the start of the study burst where we should not consider sending notifications. Example: 3
* **notificationBlackoutDaysFromEnd** (Number) Number of days at the end of the study burst where we should not consider sending notifications. Example: 3
* **numActivitiesToCompleteBurst** (Number) Number of activity days that the user needs to complete to complete the study burst. After this, we do not message the user for this burst. Example: 10
* **numMissedConsecutiveDaysToNotify** (Number) Number of consecutive days the user misses before we send them a notification. This includes the day we send the notification. Example: 3
* **numMissedDaysToNotify** (Number) Number of cumulative days within a single study burst that the user misses before we send them a notification. This includes the day we send the notification. Example: 4
* **preburstMessagesByDataGroup** (String Map) Messages we send to each user the day before the study burst begins, keyed by data group. This doesn't count against the notification limit. Example: {"notification_group_A", "A new study burst begins tomorrow!}
* **requiredDataGroupsOneOfSet** (String Set) Set of data groups the user must be a member of to receive notifications. The user only needs to be a member of one of these data groups. Example: ["notification_group_A"]
* **requiredSubpopulationGuidSet** (String Set) Set of subpopulations that the user needs to be a part of and consented to in order to receive notifications. This is useful if notifications is a separate consent. Otherwise, this is most likely just the study ID (default subpopulation). Example: "sage-mpower-2"

# Testing the Notifications Worker

1. Ensure the Bridge Server (and its dependencies such as Redis and MySQL) and the Worker Platform are both running.
2. In the AWS console, go to Simple Queue Service (SQS), select the queue your Worker Platform reads from, and send the following message:

        {
          "service":"ActivityNotificationWorker",
          "body":{
            "studyId":"api",
            "date":"2018-05-05",
            "tag":"manual test"
          }
        }

    "studyId" is the study you want to run the notifications worker on. "date" is the date that you want to be processed. "tag" is descriptive text used for logging purposes.

# See Also

[Notification Worker Design Doc](https://sagebionetworks.jira.com/wiki/spaces/BRIDGE/pages/438665217/Activity+Burst+Notifications)

[Notification Config Documentation](https://sagebionetworks.jira.com/wiki/spaces/BRIDGE/pages/505184257/Notification+Configuration)