# Overview of model objects

This library utilizes model classes (aka [POJOs](https://en.wikipedia.org/wiki/Plain_old_Java_object)) to
make the data from the JSON Api read- and writeable in Java. To simplify documentation, this process is outsourced
to this wiki page.

Visit the docs for the [Management API](https://healthchecks.io/docs/api/) on healthchecks.io for
detailed descriptions of the routes and responses available.

**Models available:**

- [Check](#check)
- [Ping](#ping)
- [Status Flip](#statusflip)
- [Integration](#integration)

## Check

[_(Back to the Top)_](#overview-of-model-objects)

The `Check` class represents a status check.

`(!)` means that this value is not available in read-only mode.

- `name`: The name of the status check (e.g. "My Check").
- `tags`: A string with all tags attached to the status check, seperated with spaces (e.g. "cron docker debian").
- `description`: The description of the status check.
- `graceTime`: The amount of time (in seconds) a check can be too late before an alert is triggered.
- `lastDuration`: The execution time (in seconds, this is the unit the API provides...)
- `pings`: The amount of pings the check has received so far.
- `status`: The status of the ping. This can either be "new", "up" or "down".
- `lastPing`: The time of the last ping (if there wasn't one yet: `null`).
- `nextPing`: The expected time of the next ping (if there isn't one: `null`). This value is only set if the check uses a cron schedule.
- `manualResume`: Whether this check can only be resumed manually once it has been paused (`false` by default). If not, a ping to this endpoint will reactivate the check.
- `methods`: Can either be `""` (default) or `"POST"`. If it is set to `"POST"`, the Pinging API will accept POST requests only.
- (!) `pingUrl`: The URL which can be used to mark the check as done/started/failed.
- (!) `updateUrl`: The URL to update the check.
- (!) `pauseUrl`: The URL to pause the check.
- (!) `integrations`: The integrations which are activated for this check. As the API only returns the IDs of the integrations (seperated by comma), I'd recommend using `HealthchecksManager#getIntegration()` to retrieve all intergrations if you want to actually use them. 
- `schedule`: The cron schedule (visit [crontab.guru](https://crontab.guru/) for the format) of the check. Can either be this or `timeout`.
- `timeZone`: The timezone specified for the cron job (e.g. "UTC" or "CET").
- `timeout`: The expected number of seconds (fixed) between each ping. Can either be this or `schedule`.
- `readOnlyKey`: **Only** available when using a read-only API key. This is also called `uniqueKey` and is used to identify the check at some endpoints (because you don't receive the actual UUID of the check). Is not present when using a full-access API key.
- `unique`: The values (String array) which must be unique to treat a check as an individual object (allowed: `name`, `tags`, `timeout`, and `grace`). Example: If you set this to `name`, two checks with the name "Test" will be treated as if they were the same (e.g. the check will be updated instead of creating a new one).

Methods:

- `boolean usesCronSchedule()`: Whether this check uses the cron schedule or the fixed number of seconds (`timeout`).
- `boolean isReadOnly()`: Whether this check was retrieved with a read-only API key.
- (!) `boolean hasIntegration(Integration integation / String id)`:
Whether an integration (`integration` / with id `id`) is enabled for 
this check.
- (!) `String getUuid()`: Parsed the check UUID from the ping url.
- `String getUuidOrUniqueKey()`: Returns the unique key if in read-only mode, otherwise the UUID is returned.



## Ping

[_(Back to the Top)_](#overview-of-model-objects)

⚠️ Pings are not available in read-only mode ⚠️ 

The `Ping` class represents a single ping to a single check.

If you have a free account, the last 100 pings will be retrieved,
otherwise you will get the last 1000 pings of a check.

- `type`: The type of the ping (can be `start`, `success`, `fail`).
- `timestamp`: The date of the ping.
- `pingIndex`: Starts at 1 and counts up for every ping received.
- `scheme`: Indicates how the ping was received (can be `http`, `https` or `email`).
- `remoteAddress`: The IP of the ping sender.
- `method`: The request method of the HTTP request (can be `GET`, `POST`, `PUT`, `DELETE`).
- `userAgent`: The user agent of the HTTP request. For example, `healthchecksio-java`'s user agent is `healthchecksio-java:<version>`.
- `duration`: The duration of the event (if a /start request was sent before this), including milliseconds.

## StatusFlip

[_(Back to the Top)_](#overview-of-model-objects)

The `StatusFlip` class represents an up/down event for a check.

- `timestamp`: The date of the event.
- `up`: Whether this check went up/down.

## Integration

[_(Back to the Top)_](#overview-of-model-objects)

The `Integration` class represents a notification channel registered in healthchecks.io. You can find the notification channels available
[here](https://github.com/healthchecks/healthchecks/blob/63beeb05a177f4c47d4bad46b511d37973b38416/hc/api/models.py#L28) in
the source code.

- `id`: The id of the integration. This is the one which is returned for
a single check as well.
- `name`: The user-specified name of the integration.
- `kind`: The internal name of the integration (available in the source code).
