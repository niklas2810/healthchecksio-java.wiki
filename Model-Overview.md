# Overview of model objects

This library utilizes model classes (aka [POJOs](https://en.wikipedia.org/wiki/Plain_old_Java_object)) to
make the data from the JSON Api read- and writeable in Java. To simplify documentation, this process is outsourced
to this wiki page.


## Check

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


