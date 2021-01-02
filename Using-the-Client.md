Creating a Healthchecks client is quite straightforward.

```java
//Creates a new healthchecks.io pinging client for the specified UUID
HealthchecksClient client = Healthchecks.forUuid("<uuid>"); 
```

Use these commands to send events to healthchecks.io:

```java
client.start(); //The job has just begun
client.success(); //The job was completed successfully
client.fail(); //The job failed unexpectedly
client.exitCode(5); //The job exited with a specific exit code. Non-Zero exit codes will trigger alerts.
```

Every method also supports an attached message:

```java
client.fail("Could not execute the job: " + reason); //Sends this string to healthchecks.io, which will be visible on the dashboard
```

You can use a custom host as well:

```java
HealthchecksClient client = Healthchecks.forUuid("healthchecks.example.com", "<uuid>");
```